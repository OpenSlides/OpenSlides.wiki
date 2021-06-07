## Payload
```
{
// Required
    id: Id;

// Optional
    name: string;
    read_group_ids: Id[];
    write_group_ids: Id[];
}
```

## Action
Updates the chat group. Only enabled, if `meeting/enable_chat` is true.

## Permissions
The request user needs `chat.can_manage`.
