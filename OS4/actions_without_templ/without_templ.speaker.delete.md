## Payload
```
{id: Id}
```

## Action
Deletes the given speaker.

## Permissions
If the `speaker/meeting_user_id` is from the request user id, it is allowed. Otherwise, the request user needs `list_of_speakers.can_manage`.
