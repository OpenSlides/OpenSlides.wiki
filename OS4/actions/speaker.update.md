## Payload
```
{
// Required
    id: Id;

// Optional
    marked: boolean;
    pro_speech: boolean;
    contra_speech: boolean;
}
```

## Action
Updates the given speaker:
- `pro_speech` and `contra_speech` are only allowed, if `meeting/list_of_speakers_enable_pro_contra_speech` is true.

## Permissions
The request user needs either:
- `list_of_speakers.can_manage`
- `list_of_speakers.can_see` and the request user is the the speaker' user

If the request user does not have `list_of_speakers.can_manage` and `meeting/list_of_speakers_can_set_mark_self` is false, the field `marked` is not allowed to be updated.
