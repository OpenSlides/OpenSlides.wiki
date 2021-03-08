## Payload
```
{id: Id;}
```

## Action
Sets the state to *finished*. Only allowed for polls in the *started* state.

If `meeting/poll_couple_countdown` is true, the countdown given by `meeting/voting_countdown_id` must be *reset* (see [[Countdowns#reset-a-countdown]]).

## Permissions
The request user needs:
- `motion.can_manage_polls` if the poll's content object is a motion
- `assignment.can_manage` if the poll's content object is an assignment
- `poll.can_manage` else
