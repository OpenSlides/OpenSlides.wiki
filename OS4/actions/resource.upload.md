## Payload
```
{
// Required
    token: string
    file: string; // base64 encoded
    filename: string;
    organisation_id: Id;
}
```

## Action
uploads a file and set it is a resource with the token `token`:
- the mimetype is guessed from the filename. Currently, only images are supported (use the same mimetype validation here as for [[mediafile.upload]]).
- The content is base64 encoded in `file`
- The filesize is taken from decoding `file`
- The `token` must be unique within the organisation. If one uploads a resource to an existing token, the old resource is deleted.
- The file must be uploaded to the mediaservice and not stored in the datastore, see https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/interfaces/media-service.txt

## Permissions
The user needs to have the organisation management level `can_manage_organisation`.
