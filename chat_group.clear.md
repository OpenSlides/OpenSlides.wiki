## Payload
```js
{
  // Required
  chat_group_id: Id;
}
```

## Action

Every `chat_message` in the respective `chat_group` (dedicated by the key `chat_group_id`) will be deleted.

## Permission

A user needs the permission `chat.can_manage` to execute this action.