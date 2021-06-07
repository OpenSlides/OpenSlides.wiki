## Payload
```
{
    meeting_id: Id;
    chat_group_ids: Id[];
}
```

## Action
All `chat_group_ids` of the meeting must be given in the new order. Sets the `weight` field accordingly.

## Permissions
The request user needs `chat.can_manage`.
