# Organisation level: New features in OpenSlides 4

### Main structure
- OS3 instance = meeting
- OS3 configs are now fields of meetings and called settings
- Each OS3 model except users are meeting-specific: E.g. does a motion now have a `meeting_id`.
- There is one organisation (currently only one default organisation is supported)
- An organisation has many committees
- A committee has many meetings
- [ER-Diagram](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=modellierung.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FOpenSlides%2FOpenSlides%2Fopenslides4-dev%2Fdocs%2Fmodellierung.drawio)

TODO: Weiterleitungsstruktur

### Users
- User are not part of a meeting anymore
- There is a centralized user management view
- Support of _temporary_ users: This is a user, which has a `meeting_id`, so he is associated to a meeting.
- Support of guest users: A user which is not associated to a committee can participate in a committees meeting, if he is in `meeting/guest_user_ids`.

### Temporary users
There is the need to quickly create new users in an active meeting. Since the main user management is external and only a few people can manage users (see the permission section), a local admin in a meeting should be able to create users. These _temporary_ users are associated with the meeting, so they can **not**:
- see the organization level, so they do not have access to the organisation and committee.
- have a role
- be guests in other meetings

There are extra actions to handle temporary users. The user manage views within the meeting in the client are only available for temporary users. Non-temporary users must be edited in the global user management views.

TODO: merge to non temporary

### User association to committees
A user can be a member or manager of a committee (two relations: `committee/member_ids` and `committee/manager_ids`). If he is in at least one relation, he can see the committee. Note that temporary users cannot be in these relations.

### User association to meetings
A user is associated to a meeting, if he is in at least one group of the meeting, or the meeting is in `user/guest_meeting_ids`.

For temporary users (`meeting/temporary_user_ids`) one group is required, so it must not be checked. The action service has to ensure, that these users are put into the `meeting/default_group_id`, if the client unsets all groups.

All the user ids are collected in `meeting/user_ids` to quickly check if a user is associated with a meeting.

### User permissions in the organisation level
- In a meeting, permissions are managed as in OS3:
  - Groups do have some permissions
  - A user has the union of permissions of all his groups
  - A user is a _admin_ of the meeting, if he is in `meeting/admin_group_id`. A admin has every permission in the meeting
- Committees:
  - Managers:
    - Can see all meetings
    - Can manage meetings: Create, delete, set a template, import, export, assign members to meetings, ...
    - Can do everything a member can do
    - Do not have admin permissions per default due to the fact they are managers. They can be admins, but the committee-manager is not transitive into the meeting.
  - Members: Can see each meeting to which the member is assigned (via membership through a group in that meeting).
- Organisation level: Every user can have an extra flag `user/organisation_management_level` which controls the permission level for the organisation and the registered users.
  - `superuser`: Can do everything in the whole organisation and all meetings (except reading personal notes of others and password hashes).
  - `can_manage_organisation`: Can do everything that someone with `can_manage_users` can do plus creating, editing and deleting committees and administrating resources and the motion forwarding structure. A organisation manager is indirectly a committee manager for every committee.
  - `can_manage_users`: Can create, update and delete common users including upgrading temporary users to common users, setting users to active or not (`is_active`) and modify basic fields. Can see all committees and all meetings within and can assign users to committees as members or managers as well as users to meetings as guests. Rationale: The user manager is the instance to control the access of users to committees/meetings. Knowledge about the meetings is needed, e.g. for merging non temporary users and assigning guests.

### Resources
There is the need to have custom logos and fonts not only in each meeting. Resources are some kind of lightweight mediafiles. They can be uploaded by users with a role including `can_manage_organisation` and assigned to _tokens_. These are currently available tokens:
- `web_header`

The tokens must be unique. A resource is not protected, so a resource can be downloaded without any permissions.

Next to mediafiles, the actual filedata is saved in the media service. When doing an upload there, one can say if it is a resource or a mediafile. When accessing a resource in the mediaservice, the media service must ask the backend if the resource exists, but no other permissions checks have to be done. So there are two URLs to download files: one for mediafiles and the second one for resources. 