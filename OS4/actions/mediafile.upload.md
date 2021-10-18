## Payload
```
{
// Required
    title: string;
    meeting_id: Id;
    file: string; // base64 encoded
    filename: string;

// Optional
    access_group_ids: Id[];
    parent_id: Id;
}
```

## Action
The parent (`parent_id`; if given) must be a directory (flag `mediafile/is_directory`). The access groups and parent must be from the same meeting. The created mediafile is not a directory, so `mediafile/is_directory` must be set to false. The `create_timestamp` must be set. Additional fields must be filled:
- `inherited_access_group_ids` and `is_public` must be set. See [[Mediafiles]].
- `mimetype` is guessed by the `filename`.
- `pdf_information`: If the mimetype is `aplication/pdf` this pbject needs to be filled:
    ```
    {
        pages: number;
        encrypted: boolean;
    }
    ```
    It is tried to get the amount of pages from the pdf. If it is encrypted or the extraction fails `pages` will be set to 0 and `entrypted` to true.
- `filesize`: Size of the file in bytes.

The `file` is not stored into the datastore but uploaded to the mediaservice.

A `list_of_speakers` will be created always on uploading a mediafile, so the field can be considered `required`. But it can't be set `required`, because the mediafile-directory has no speakers list and prevents the technical setting of `required` for the collection `mediafile`.

## Permissions
The request user needs `mediafile.can_manage`.
