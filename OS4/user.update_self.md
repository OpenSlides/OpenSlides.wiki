## Payload
```
{
// Optional
    username: string;
    about_me_$: HTML;
    email: string;
}
```

## Action

Updates the request user. If the request user is temporary, only the associated meeting is allowed to be in `about_me_$`.

## Permissions

The user must not be the anonymous.
