# Payload

```
{
    mediafile_id: Id
}
```

# Returns

```
{
    ok: True,
    filename: string,
}
```
or `{ok: False}` on errors

# Logic

This presenter is called by the mediaservice, so it can get check permissions and get the filename of the mediafile.

On every error `{ok: False}` is returned. The presenter fetches the mediafile with the given id. It is checked that is exists and is not a directory. If it exists, permissions are checked, whether the user can see the mediafile. This is the same logic as the see-property in the [[Mediafile restrictions|mediafile-restrictions]]. If everything is fine, the filename is returned to the caller.
