## Payload
```
{id: Id}
```

## Action
Deletes the given speaker

## Permissions
If the `speaker/user_id` is the request user id, it is allowed. Otherwise does the request user need `list_of_speakers.can_manage`.
