## Payload

```js
{
  meeting_id: Id;
}
```

## Action

The meeting will be duplicated as it is including all its items. That means, that every motion, every topic, every mediafile, every assignment and so will be duplicated to. Users should not be duplicated, instead the existing users from the source meeting should be included in the new meeting as part of the default- or admin-group.

## Permissions

A user has to have at least the `OML.can_manage_organization`-permission.