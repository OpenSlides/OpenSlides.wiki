The user model generally does not belong to a meeting (in contrast to OS3). _Normal_ users are organisation-wide and managed within a centralized management view. There are two specialized types of users:

### Temporary users
A _temporary_ user (in contrast to a normal user) explicitly belongs to a meeting. A temporary user has the `user/meeting_id` set. normal users do not have this relation set.

So a user is either a temporary or a normal user.

Temporary users are completely restricted to the one meeting: They only can access this meeting (not the committee or other meetings) and participate in it. They cannot have an organisation level set. There are extra actions to handle temporary users due to other permission requirements and special logic for temporary users.

Temporary users must always have their `user/group_$_ids` set. It must not be empty (See [user association to meetings](users#user-association-to-meetings) below) and can be set to the `meeting/default_group_id`, if the client unsets all groups.

### Guest users
In the context of a meeting, a user can be a _guest_ of the meeting, when the user is in the relation `meeting/guest_ids`. The user is not in any group and has the permissions of the meeting's default group.

Note: It is allowed that a user can also have groups assigned, this does not change anything regarding the association to the meeting. For permissions, if there are groups assigned, these groups must be used to determinate the user's permissions.

Temporary users cannot be guests in other meetings.

## User association to committees
A non-temporary user can be a member or manager of a committee (relations: `committee/member_ids` and `committee/manager_ids`). If he is in at least one relation, he can see the committee. It is allowed to be in both relations - if so, the user is a manager.

## User association to meetings
A user is associated to a meeting, if he is in at least one group of the meeting, or the meeting is in `user/guest_meeting_ids` (or the user is in `meeting/guest_ids`).

Temporary users must always have at least one group set. This allows for not checking `meeting/temporary_user_ids` as a third association option.

All the user ids are collected in `meeting/user_ids`. THis is mainly for the client and autoupdate system - the server can use more efficient ways of querying whether a user is assigned to a meeting.
