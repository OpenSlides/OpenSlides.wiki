## Payload
```
{
    id: Id;
    permission: string;
    set: boolean;
}
```

## Action

The string `permission` is added (`set=True`) or removed (`set=False`) to the group. If it is added and it already is in the array or removed and it wasn't there, no error must be returned.

## Permissions

The user needs `user.can_manage`.
