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

## Basic _see_ property:
The user can _see_ a chat group if any of:
- The user is an admin in the meeting
- The user has groups in common with `chat_group/read_group_ids`.

## Group restrictions

Group A: The user can _see_ the chat_group.
