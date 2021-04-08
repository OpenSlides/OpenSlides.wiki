## Payload
```
{ id: Id; }
```

## Action
If the user is a temporary user an error must be raised. A random password is generated, set as the current one and the default password. The use case is a bulk action "generate password".

## Permissions
The request user needs the organisation management level `can_manage_users`.
