There are two types of mediafiles: _meeting-wide_ mediafiles and _organization-wide_ mediafiles, determined by the `owner_id`. They work basically in the same way, but each have some special functionality. If not further specified, the following applies to all mediafiles.
Meeting mediafiles are only be shown in the meeting, organization mediafiles are usually only shown in the meeting, may however also be viewed in the meetings under certain conditions (see 'Organization-wide mediafiles/Publishing')

## General

Mediafiles can be used to structure and store files inside a meeting or the organization. Mediafiles are ordered in a tree-like structure, where leaves can be actual _files_. All inner nodes must be _directories_. Since files and directories share a lot in common regarding metadata, one single model (`mediafile`) is used to represent both. Whether a mediafile is a file or directory is determinated by the method of creation (`mediafile.create_directory` and `mediafile.upload`) and stored in `mediafile/is_directory` for quick access.

The difference between files and directories is that directories do not have data set for `token`, `filesize`, `filename`, `pdf_information`, and `mimetype`. Files can be accessed via the media service. When PDFs are uploaded, metainfo is saved to `pdf_information`, that is used, when projecting the PDF.

It must be asserted that the tree structure of each `owner` only contains valid mediafiles: A meeting can only have mediafiles belonging to it in its tree; the organization can only have organization-wide mediafiles in its tree.

### The `meeting_mediafile` model

The `meeting_mediafile` is a connection model between the `mediafile` and the `meeting`. It exists to save meeting-internal mediafile data.
How many and what `meeting_mediafile`s a `mediafile` can/should have is determined based on whether the owner is a meeting or the organization.
A mediafile may only have up to one meeting_mediafiles per meeting.

There are access permissions for meeting_mediafiles. First note that there are exceptions disabling all access controls (see below). Users must have `mediafile.can_see` to access any mediafile in the meeting, further access restrictions are determined in accordance with access data saved in the meeting_mediafile connection the mediafile and the meeting in question.
Each meeting_mediafile has `access_group_ids`. A user can access a corresponding mediafile if he is at least in one group (or the meeting's admin group). If no groups are set (`access_group_ids=[]`), the mediafile is accessible by everyone. Since mediafiles are tree-ordered, children inherit their parents access groups. The `meeting_mediafile/inherited_access_group_ids` is the intersection of the access groups of the observed mediafile and all parent ones (parent, grandparent, ...) in that meeting. This results in a situation where `[]` can have two meanings:

1. Public to everyone
2. Some parent has access groups that have no intersection to the childs. So nobody (except the meeting's admin) can see the mediafile

In this case (`inherited_access_group_ids==[]`), `meeting_mediafile/is_public` decides: If it is true, a user can access the mediafile.

Files (images/fonts) can be used as logos and fonts per meeting, see the `meeting_mediafile/used_as_logo_*_in_meeting_id` and `meeting_mediafile/used_as_font_*_in_meeting_id` relations. Valid mimetypes are defined [in the client](https://github.com/OpenSlides/openslides-client/tree/main/client/src/app/site/mediafiles/models/view-mediafile.ts#L13).

If a mediafile can be viewed in a meeting but doesn't have a meeting_mediafile for this meeting (which can only happen for published organization mediafiles, reason: see below), OpenSlides acts as if there was one, with the following access data:
- the meetings admin group in `inherited_access_group_ids` and
- `is_public` == False and
- if the meeting mediafile doesn't have a parent:
   - the meetings admin group in `access_group_ids`

## Meeting-wide mediafiles

Meeting-wide mediafiles cannot have the `token` and `published_to_meetings_in_organization_id` fields set and always have exactly one `meeting_mediafile`, which is always in the mediafiles owner meeting.

## Organization-wide mediafiles

Organization-wide mediafiles follow the same basic structure, but cannot have meeting_mediafiles unless they are published (see below).

They can have a `token`. If a mediafile has a token, it is accessible by anyone, even users which are not logged in. This feature is necessary to provide dynamic control of the design, e.g. fonts and logos.

Since organization-wide mediafiles don't have any other way to control permissions and visibility on the organization level, every logged-in user can see them and no permission checks have to be done.

### Publishing

Organization-wide mediafiles can be published.
This is done by setting  the field `mediafile/published_to_meetings_in_organization_id` to the organization id. The reverse relation `published_mediafile_ids` then serves as a practical way to access all published meetings.

When publishing a file, all descendant files are also published along with it. When unpublishing, all descendant files are also unpublished.
Unpublishing a file leads to the deletion of all of its meeting data (i.e. the deletion of all related meeting_mediafiles).

Publishing and unpublishing can only happen starting from a top-level file/directory. Or in other words: A published mediafile must either have a published parent or no parent at all.

Publishing doesn't lead to the automatic creation of meeting_mediafiles for all meetings in the organization, although OpenSlides will interpret the file as having certain access restrictions (See 'The meeting_mediafile model'). This is to avoid the instantaneous creation of millions of meeting_mediafiles when a large enough directory is published in a large enough organization (think: 200 file directory tree being published in an organization with 5000 meetings).
Meeting_mediafile instances with specific data will only be created if meeting-specific data is set afterwards by f.E. changing access groups or projecting a file. In such cases implicit access data will become explicit (only unless its overwritten by the action, of course).
