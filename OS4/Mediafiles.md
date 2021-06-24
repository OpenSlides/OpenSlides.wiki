Mediafiles can be used to structure and store files inside a meeting. Mediafiles are ordered in a tree-like structure, where leafes can be actual _files_. All inner nodes must be _directories_. Since files and directories share a lot in common regarding metadata, one single model (`mediafile`) is used to represent both. If a mediafile is a file or directory is determinated by the method of creation ([[mediafile.create_directory]] and [[mediafile.upload]]) and stored in `mediafile/is_directory` for quick access.

The difference betwwen files and directories is, that directories do not have data set for `filesize`, `filename`, `pdf_information`, and `mimetype`. Files can be accessed via the media service. When PDFs are uploaded, metainfo is saved to `pdf_information`, that is used, when projecting the PDF.

Files (images/fonts) can be used as logos and fonts per meeting, see the `used_as_logo_$_in_meeting_id` and `used_as_font_$_in_meeting_id` relations. Valid mimetypes are defined [in the client](https://github.com/OpenSlides/openslides-client/blob/7bd92648a46b4872d7e0ed881649d6b430483e8e/client/src/app/site/mediafiles/models/view-mediafile.ts#L13).

There are access permissions for mediafiles. First note, that there are exceptions disabling all access controls, see below. Users must have `mediafile.can_see` to access any mediafile of the meeting. Each mediafile has `access_group_ids`. A user can access a mediafile, if he is at least in one group (or the meeting's admin group). If no groups are set (`access_group_ids=[]`), the mediafile is accessible by everyone. Since mediafiles are tree-ordered, the access groups from a children also inherit the parent ones. The `inherited_access_group_ids` is the intersection of the access groups of the mediafile and all parent (grandparent, ...) ones. THis results in the situation, that `[]` can have two meanings:

1. Public to everyone
2. Some parent has access groups that have no intersection to the mediafile ones. So nobody (except the meeting's admin) can see the mediafile

In this case (`inherited_access_group_ids==[]`), `is_public` decides: If it is true, a user can access the mediafile.
