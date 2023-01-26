## Payload
```
{id: Id;}
```

## Action
It is only allowed, if the given speaker is currently speaking. Sets the `end_time` of the current speaker to the current system time.

If `meeting/list_of_speakers_couple_countdown` is true, the countdown given by `meeting/list_of_speakers_countdown_id` must be *reset* (see [[Countdowns#reset-a-countdown]]).

## Permission
The request user needs `list_of_speakers.can_manage`.
