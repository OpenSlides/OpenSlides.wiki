## Overview

This is a top-down view on the permission system. It is mainly split into two parts: Permissions in the [[Organisation level]] and inside a meeting. In the organization level only the field `user/organisation_management_level` ([models.yml](https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/models.yml#L112)) is evaluated and there is no anonymous user. So this level is only accessible by registered and logged in users. Access is mostly determinated by assignment, so a user can only see committees where he is a member. The `organisation_management_level` is going to be `null` for most users. Just a handful of users will have a management level assigned.

Inside a meeting it must always be ensured, that the user can access the meeting (see [[Organisation-level#user-association-to-meetings]]). Inside the meeting permissions are controlled with groups. Each group has a list of _permission strings_. There are also two special groups: the default- and the admin-group.

### Organization level

The field `user/organisation_management_level` can hold one of the following three values:
- `superuser`
- `can_manage_organisation`
- `can_manage_users`

These are hierarchical: `superuser` includes `can_manage_organisation` which includes `can_manage_users`.

A user with `can_manage_organisation` is indirectly a committee manager for every committee.

A user with `can_manage_users` can see all committees and meetings (needed for assigning users to committees and managing `meeting/guest_user_ids`). Seeing these models does not include *entering* (maybe a new terminology is needed here) committees and meetings.

Most actions rely on this field and user associations. E.g. can a user update a subset of fields of committee, if he is a committee manager (relation `committee/manager_ids`) and more fields, if he has `can_manage_organisation`. Since this is highly specific, it has to be documented for each action.

### In a meeting
A user must be associated to the meeting to access it. Users with `organisation_management_level` being `superadmin` can always access the meeting and have all permissions.

If the user is in the admin group (`meeting/admin_group_id`), he has all permissions.

Groups have a list of permissions (`group/permissions`, https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/models.yml#L877). A users list of permission strings is the union of all his groups permissions strings.

Most actions rely on a single permission. E.g. you need `projector.can_manage` to execute any projector action.

Permissions strings are hierarchical, see [permission.yml](https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/permission.yml). If a user has a permission string, he indirectly also have all nested permission strings.

Some permissions are bound to access groups. E.g. a user can write comments for comment sections, if the user is in at least one groups of `motion_comment_section/write_group_ids`. If the user is in the admin group, he is always included in these access groups, so an admin can always access the models.

Most actions are simple to described by the one permission needed. But there are more complex to check actions. The permissions are documented there.

If anonymous users are allowed (`meeting/enable_anonymous`), a anonymous user gets the id `0`. He implicitly is in the default group (`meeting/default_group_id`). It must be ensured, that this id never gets into the database, so all actions that interact with the request user are forbidden for anonymous users.
