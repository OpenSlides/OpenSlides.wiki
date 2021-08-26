## Payload
```
{
// Required
    id: Id;
    meeting_id: Id;
}
```

## Action
It must be checked, that the user belongs to the meeting. If not, raise an error. Also the user must have `user/email` set. If it is empty or invalid respond with `{"no_email": true}`.

Check the `meeting/users_email_sender`: If one of the characters `[`, `]` or `\` is in the string, raise an error (See [here](https://github.com/OpenSlides/OpenSlides/blob/7315626e18c0515b6ff61551c705156cbd5056cb/server/openslides/users/models.py#L275))

Send an email to the user with
- The `to` header set to the users email address
- The `from` header:
  Use `meeting/users_email_sender` and append a space if it is not empty. Append `<DEFAULT_FROM_EMAIL>` with `DEFAULT_FROM_EMAIL` read from the environment variables.
- The `replyto` header: `meeting/users_email_replyto` it it is not empty
- `subject` and `body`: see below.

[This is the OS3 code](https://github.com/OpenSlides/OpenSlides/blob/7315626e18c0515b6ff61551c705156cbd5056cb/server/openslides/users/models.py#L236). [And this one](https://github.com/OpenSlides/OpenSlides/blob/master/server/openslides/users/views.py#L520). Please have a look at it due to excessive error handling.

If the email could be send successfully respond with `{"send": true}` otherwise with `{"send": false}`.

### Subject
Use `meeting/users_email_subject`. The string can have placeholders like `{username}` in it. Provide
- `event_name` as `meeting/name` and
- `username` as `user/username`
to be replaced in the template (see [here](https://github.com/OpenSlides/OpenSlides/blob/7315626e18c0515b6ff61551c705156cbd5056cb/server/openslides/users/models.py#L266))

### Body
It does an equal string formatting  as for the subject. Use `meeting/users_email_body` and provide
- `event_name` as `meeting/name`
- `name` as the users short name
- `url` as `meeting/users_pdf_url`
- `username` as `user/username` 
- `password` as `user/default_password`

See [here](https://github.com/OpenSlides/OpenSlides/blob/7315626e18c0515b6ff61551c705156cbd5056cb/server/openslides/users/models.py#L252).

## Permissions
The request user needs user.can_manage in each referenced meeting.