## Payload
```
{
    // required
    collection: string,
    external_id: string
}
```
## Returns
```
{
   id: integer,
}
```
in the case one id is found.
```
{
  id: None,
  error: string,
}
```
else.

## Logic
Check for OML can_manage_organization.

It should be search for an `external_id` in the collection. If one id is found, return the id, else return an error msg and id as None.
Following error cases are properly to be encountered: "No item with 'external_id' was found." and "More then one item with 'external_id' were found."

If the collection is "user", then the saml_id should be used for the search, instead of the external_id.
