## Payload
```
{
// Optional
    username: string;
    email: string;
    gender: string;
    pronoun: string;
}
```

## Action
Updates the request user. Removes starting and trailing spaces from `username`.

## Permissions
The user must not be the anonymous.
