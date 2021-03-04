## Payload
```
{
// Required
    title: string;
    meeting_id: Id;

// Optional
    access_group_ids: (group/mediafile_access_group_ids)[];
    parent_id: Id;
}
```

## Action
The parent (`parent_id`; if given) must be a directory (flag `mediafile/is_directory`). The access groups and parent must be from the same meeting. The created mediafile is a directory, so `mediafile/is_directory` must be set to true. The `create_timestamp` must be set. Additional fields must be filled:
- `inherited_access_group_ids` and `is_public` must be set. See [[Mediafiles]].
- `mimetype`, `pdf_information`, `filesize`, `filename` are set to `null`.

## Permissions
The request user needs `mediafile.can_manage`.
