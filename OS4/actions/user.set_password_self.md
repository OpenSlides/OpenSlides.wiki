## Payload
```
{
    old_password: string;
    new_password: string;
}
```

## Action
If the `old_password` is equal to the current one, the password is set to `new_password` for the request user.

## Permissions
Not allowed for the anonymous. If the request user has a meeting scope, the user needs `user.can_change_own_password` in the meeting.
