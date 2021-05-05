## Payload
```
{
// required
    content_object_id: Fqid;

// At least one has to be given
    star: boolean;
    note: HTML;
}
```

## Action
The `personal_note/meeting_id` is set to the meeting id of the content object. The `personal_note/user_id` is set to the request user, which must not be the anonymous. Fails, if there is already a personal note for the content object and the user (-> `user_id` and `content_object_id` are unique together).

# Permissions
The user must be associated to the meeting and must not be the anonymous user.

**Ludwig:** It is not clear, what that means: When is a user associated to a meeting?
