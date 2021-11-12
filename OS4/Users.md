The user model generally does not belong to a meeting (in contrast to OS3). A user has a scope, which is mostly used to determinate, who can update a user

## User scopes
- _Meeting_: The user is assigned to exactly one meeting and no committee. **Proposal: The user is assigned to exactly one meeting**
- _Committee_: The user is assigned to exactly one committee and all assigned meetings belong to this committee.
- _organization_: None of the above: The user is in multiple meetings or committees.

## User association to committees
A user is assigned to a committee with the `committee/user_ids` relation. The permissions are done with `user/committee_$_management_level`.
**Proposal: A user is associated to a committee, if he has a committee_management_level for this committee or is associated via group-membership to minimum 1 meeting of the committee. The fields committee/user_ids respectively user/committee_ids just reflect the historical alltime-relations until the Issue https://github.com/OpenSlides/openslides-backend/issues/1018 is resolved.**  

## User association to meetings
A user is associated to a meeting, if he is in at least one group of the meeting. There is a calculated relation `user/meeting_ids`, that the client can use. There is also a calculated reverse relation `meeting/user_ids`.

## Permissions for altering a user
Whether the request user is allowed to execute the action depends on the scope of the updated user:
- _organization_:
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

## User delegations

A user can delegegate his vote right to another user (`user/vote_delegated_$_to_id`) and a user can receive delegations (`user/vote_delegations_$_from_ids`). These relations are setup per meeting. It is not allowed to delegate to oneself and it is not allowed to receive delegations and delegate, too. So one relation has to be not set all the time.