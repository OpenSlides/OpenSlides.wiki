The user model generally does not belong to a meeting (in contrast to OS3). A user has a scope, which is mostly used to determinate, who can update a user

## User scopes
- _Meeting_: The user is assigned to exactly one meeting and no committee.
- _Committee_: The user is assigned to exactly one committee and all assigned meetings belong to this committee.
- _Organisation_: None of the above: The user is in multiple meetings or committees.

## User association to committees
A user is assigned to a committee with the `committee/user_ids` relation. The permissions are done with `user/committee_$_management_level`.

## User association to meetings
A user is associated to a meeting, if he is in at least one group of the meeting. There is a calculated relation `user/meeting_ids`, that the client can use. There is also a calculated reverse relation `meeting/user_ids`.

## Permissions for altering a user
Whether the request user is allowed to execute the action depends on the scope of the updated user:
- _Organisation_:
  The request user needs the OML `can_manage_users`
- _Committee_:
  The request user needs at least one of:
  * the OML `can_manage_users`
  * the CML `can_manage` in the committee
- _Meeting_:
  The request user needs at least one of:
  * the OML `can_manage_users`
  * the CML `can_manage` in the meeting's committee
  * `user.can_manage` in the meeting
