## Fields

```js
{
  // Group A
  chat_group_id
  content
  user_id
  timestamp
}
```

## _See_ property

A user can see a `chat_message`, if they can _see_ its "container" `chat_group` (specified by the key `chat_group_id`).

## Group restrictions

A user must _see_ a `chat_message`.