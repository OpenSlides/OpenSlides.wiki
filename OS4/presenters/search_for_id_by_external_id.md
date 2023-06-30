## Payload
```
{
    // required
    collection: string
    external_id: string
    context_id: int  // if collection is group, this must be the meeting_id, for meeting it is the committee_id and for committee it is the 1 for the Organization.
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

It should be search for an `external_id` in the collections group, meeting and committee in the given context, i.e. meeting, committee or organization. If one id is found, return the id, else return an error msg and id as None.
Following error cases are properly to be encountered: "No item with 'external_id' was found." and "More then one item with 'external_id' were found."

Searching for the saml_id of user, see https://github.com/OpenSlides/OpenSlides/wiki/search_users
