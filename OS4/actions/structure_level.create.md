**THIS IS A DRAFT AND NOT CURRENTLY IMPLEMENTED.**

## Payload

```js
{
    // Required
    name: String;
    meeting_id: Id;
}
```

## Action

This action creates a new structure_level with the given name and adds it to the collection of `structure_levels` in a meeting given by the `meeting_id`.

## Permissions

A user needs at least `user.can_manage`.