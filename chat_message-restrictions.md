## Fields

```js
{
  // Group A
  id
  content
  timestamp

  user_id
  chat_group_id
  meeting_id
}
```

## _See_ property

A user can see a `chat_message` if they can _see_ the respective `chat_group` (given by the key `chat_group_id`).

## Group restrictions

Group A: A user can _see_ a `chat_message`.