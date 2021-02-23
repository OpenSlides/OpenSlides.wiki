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

Updates the personal note. The `user_id` of the personal note must be the request user id.

# Permissions

The user must be associated to the meeting and must not be the anonymous user.
