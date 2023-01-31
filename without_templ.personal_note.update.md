## Payload
```
{
// Required
   id: Id;

// Optional
    star: boolean;
    note: HTML;
}
```

## Action
Updates the personal note.

## Permissions
The `user_id` of the personal note must be the request user id and the user must be associated to the meeting.
(In branch *feature_remove_template_fields* it will be: The `meeting user_id` of the personal note must be of the request user id and an associated meeting.)