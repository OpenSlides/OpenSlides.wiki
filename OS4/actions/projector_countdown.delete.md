## Payload
```
{
// Required
    id: Id;
}
```

## Action
Deletes the projector countdown. Not allowed, if the `used_as_list_of_speaker_countdown_meeting_id` relation is set.

## Permissions
The request user needs `projector.can_manage`.
