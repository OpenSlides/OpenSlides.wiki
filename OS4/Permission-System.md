## Overview
This is a top-down view on the permission system. It is mainly split into three parts:
1. Permissions in the [[Organisation level]]. In the organisation level only the field `user/organisation_management_level` ([models.yml](https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/models.yml#L112)) is evaluated and there is no anonymous user. So this level is only accessible by registered and logged in users. Access is mostly determinated by assignment, so a user can only see committees where he is a member. The `organisation_management_level` is going to be `null` for most users. Just a handful of users will have a management level assigned.
2. Committee permission in `user/committee_as_manager_ids`/`committee/manager_ids`. Users with the organisation management level `superadmin` are automatically member and manager of each committee.
3. Permissions inside a meeting: Inside a meeting it must always be ensured, that the user can access the meeting (see [[Users#user-association-to-meetings]]). Inside the meeting permissions are controlled with groups. Each group has a list of _permission strings_. There are also two special groups: the default- and the admin-group.

### Organisation level
The field `user/organisation_management_level` can hold one of the following three values:
- `superadmin`
- `can_manage_organisation`
- `can_manage_users`

These are hierarchical: `superadmin` includes `can_manage_organisation` which includes `can_manage_users`.

A user with `superadmin` can do everything: He is allowed to see non-personal models (e.g. not personal notes or password hashes of other users), but can enter every committee and meeting and is transitively manager of each committee and admin of each meeting.

A user with `can_manage_organisation` is indirectly a committee manager for every committee. The user can create, edit and delete committees and administrating resources and the motion forwarding structure.

A user with `can_manage_users` can see all committees and meetings (needed for assigning users to committees and managing `meeting/guest_user_ids`). Seeing these models does not include *accessing* committees and meetings (i.e. open a meeting in the browser). The user can create, update and delete normal users including upgrading temporary users to normal users, setting users to active or not (`is_active`) and modify basic fields. The user can assign users to committees as members or managers as well as users to meetings as guests. Rationale: The user manager is the instance to control the access of users to committees/meetings. Knowledge about the meetings is needed, e.g. for merging non temporary users and assigning guests.

### Committees
Users associated to committees are either members or managers. Members can see and access the associated meetings and basic properties of the committee.

Managers can do everything a member can do as well as see all meetings of the committee. A manager can create, delete, update meetings, set a meeting as the template, import meetings, export meetings and assign members to meetings.

Managers do not have implicit admin permissions due to the fact they are managers. They can be admins, but the committee-manager is not transitive into the meeting.

### In a meeting
A user must be associated to the meeting to access it. Users with `organisation_management_level` being `superadmin` can always access the meeting and have all permissions.

If the user is in the admin group (`meeting/admin_group_id`), he has all permissions.

Groups have a list of permissions (`group/permissions`, https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/models.yml#L877). A users list of permission strings is the union of all his groups permissions strings.

Guests and anonymous users have the permissions of the default group (`meeting/default_group_id`). If a guest also has groups assigned, the permissions are taken from those groups and not the default one.

Most actions rely on a single permission. E.g. you need `projector.can_manage` to execute any projector action.

Permissions strings are hierarchical, see [permission.yml](https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/permission.yml). If a user has a permission string, he indirectly also have all nested permission strings.

Some permissions are bound to access groups. E.g. a user can write comments for comment sections, if the user is in at least one groups of `motion_comment_section/write_group_ids`. If the user is in the admin group, he is always included in these access groups, so an admin can always access the models.

Most actions are simple to described by the one permission needed. But there are more complex to check actions. The permissions are documented there.

If anonymous users are allowed (`meeting/enable_anonymous`), a anonymous user gets the id `0`. He implicitly is in the default group (`meeting/default_group_id`). It must be ensured, that this id never gets into the database, so all actions that interact with the request user are forbidden for anonymous users.
