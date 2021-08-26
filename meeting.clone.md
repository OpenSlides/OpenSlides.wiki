## Payload

```js
{
  meeting_id: Id;
}
```

## Action

The meeting will be duplicated as it is including all its items. That means, that every motion, every topic, every mediafile, every assignment and so will be duplicated to. Users should not be duplicated, instead the existing users from the source meeting should be included in the new meeting as part of the default- or admin-group.

## Permission

One of the following has to be true:
* The request user has the OML `can_manage_users`
* The request user has the CML `can_manage` in the given meeting's committee