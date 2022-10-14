## Payload
```
{
// Required
    id: Id;
    password: string;

// Optional
    set_as_default: boolean; // default false, if not given
}
```

## Action
Sets the password of the user given by `id` to `password`. If `set_as_default` is true, the `default_password` is also updated.

## Permissions
See [[users#Permissions-for-altering-a-user]].
