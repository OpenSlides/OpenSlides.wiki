## Payload

```js
{
    id: Id;  // required
    name: string;
    color: color;
    default_time: number;
    allow_additional_time: boolean;
}
```

## Action

This action updates a structure level given by the `id`.

The `name` must be unique in the meeting.

## Permission

A user needs at least `user.can_manage`.
