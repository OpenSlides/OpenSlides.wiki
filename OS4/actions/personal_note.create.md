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

(In branch *feature_remove_template_fields* the `personal_note/meeting_user_id` is set to a `meeting_user` associated with the request user, which must not be the anonymous.)

# Permissions
The user must be associated to the meeting and must not be the anonymous user.
