## Fields

```
// Group A
  id
  name
  weight

  read_group_ids
  write_group_ids
  meeting_id
```

## _See_ property
A user can _see_ a chat group if any of:
- The user is an admin in the meeting of the chat group (dedicated by the key `meeting_id`)
- The user is assigned to groups in common with `chat_group/read_group_ids`
- The user is assigned to groups in common with `chat_group/write_group_ids`

## Group restrictions

Group A: The user can _see_ the chat_group.
