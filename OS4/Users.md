The user model generally does not belong to a meeting (in contrast to OS3). A user has a scope which is mostly used to determinate who can update a user. **Archived meetings are ignored for the meeting scope calculation.**

## User scopes
- _Meeting_: The user is assigned to exactly one not archived meeting and has no committee or organization management rights.
- _Committee_: The user has no organization management rights and either has one committee assigned as his home_committee or is assigned to exactly one committee while not one assigned meeting belongs to any committee other than this one.
- _Organization_: None of the above: The user has organization management rights, is in multiple committees or is neither in a meeting nor in a committee.

## User association to committees
A user is associated to a committee if he has a `committee_management_level` for this committee, has it set as his home committee or is associated via group membership to at least one meeting of the committee. He will be removed if these conditions are not fulfilled anymore.

## User association to meetings
A user is associated to a meeting if he is in at least one group of the meeting. There is a calculated relation `user/meeting_ids` that the client can use. There is also a calculated reverse relation `meeting/user_ids`.

## Permissions for altering a user
Whether the request user is allowed to execute the action depends on the scope of the updated user:
- _organization_:
  The request user needs at least one of:
  * the OML `can_manage_users`
  * the CML `can_manage` in any of the updated users committees.
  * `user.can_update` in all updated users meetings 
- _Committee_:
  The request user needs at least one of:
  * the OML `can_manage_users`
  * the CML `can_manage` in the committee
  * `user.can_update` in all updated users meetings 
- _Meeting_:
  The request user needs at least one of:
  * the OML `can_manage_users`
  * the CML `can_manage` in the meeting's committee
  * `user.can_update` in the meeting

For the additional distinct field permissions see [user.update.md](https://github.com/OpenSlides/openslides-backend/blob/main/docs/actions/user.update.md).

## User delegations

A user can delegate his vote right to another user (`meeting_user/vote_delegated_to_id`) and a user can
receive delegations (`meeting_user/vote_delegations_from_ids`). These relations are set up per meeting. It
is not allowed to delegate to oneself and it is not allowed to receive delegations and delegate at
the same time. So one relation has to be not set all the time.