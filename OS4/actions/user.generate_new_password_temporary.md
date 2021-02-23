## Payload
```
{ id: Id; }
```

## Action

If the user is not temporary an error must be raised. A random password is generated, set as the current one and the default password. The use case is a bulk action "generate password".

## Permissions

The request user needs `user.can_manage`.
