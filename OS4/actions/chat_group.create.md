## Payload
```
{
// Required
    name: string;

// Optional
    read_group_ids: Id[];
    write_group_ids: Id[];
}
```

## Action
Creates a new chat group. Only enabled, if `meeting/enable_chat` is true. The `weight` must be set to `max(weight)+1` of all chat groups of the meeting.

## Permissions
The request user needs `chat.can_manage`.
