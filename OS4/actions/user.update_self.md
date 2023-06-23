## Payload
```
{
// Optional
    username: string;
    about_me_$: HTML;   This field will be moved to user_meeting in feature_remove_template_fields. You'll have to use [meeting_user.update](https://github.com/OpenSlides/OpenSlides/wiki/meeting_user.update). 
    email: string;
    gender: string;
    pronoun: string;
}
```

## Action
Updates the request user. Removes starting and trailing spaces from `username`.
 
For `about_me_$` the user can only update the values for meetings the user is assigned to (This field will be moved to user_meeting in feature_remove_template_fields).

Checks `gender` versus `organization/genders`.

## Permissions
The user must not be the anonymous.
