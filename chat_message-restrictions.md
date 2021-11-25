## Fields

```js
{
  // Group A
  id
  content
  created

  user_id
  chat_group_id
  meeting_id
}
```

## _See_ property

A user can see a `chat_message` if they have the permission `chat.can_manage` or they are in the respective `chat_group/read_group_ids` (given by the key `chat_group_id`) or they have written the `chat_message` (dedicated by the key `user_id`).

## Group restrictions

Group A: A user can _see_ a `chat_message`.