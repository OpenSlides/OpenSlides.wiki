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
Updates the chat group.

## Permissions
The request user needs `chat.can_manage`.
