## Payload
```
{
// Optional
    username: string;
    about_me_$: HTML;
    email: string;
    gender: string;
    pronoun: string;
}
```

## Action
Updates the request user. For `about_me_$` the user can only update the values for meetings the user is assigned to.
Removes starting and trailing spaces from `username`.

## Permissions
The user must not be the anonymous.
