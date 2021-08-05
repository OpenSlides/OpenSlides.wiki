# Payload

```
{
    resource_id: Id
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

This presenter is called by the mediaservice, so it can get the filename of the resource.

On every error `{ok: False}` is returned. The presenter fetches the resource with the given id. It is checked that is exists. The filename is build with the `resource/token` with the fileextension guessed from the `resource/mimetype`. If everything is fine, the built filename is returned to the caller.
