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

If the user is a temporary user an error must be raised. Sets the password of the user given by `id` to `password`. If `set_as_default` is true, the `default_password` is also updated.

## Permissions

The request user needs the organization management level `can_manage_users`.
