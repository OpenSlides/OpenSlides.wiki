**THIS IS A DRAFT AND NOT CURRENTLY IMPLEMENTED.**

## Payload

```js
{
    // Required
    id: Id;
    name: String;
}
```

## Action

This action updates a structure_level given by the `id` and sets its `name` to the given `name`.

## Permission

A user needs at least `user.can_manage`.