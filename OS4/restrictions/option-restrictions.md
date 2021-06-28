## Fields

```
// Group A
  id
  weight
  text

  poll_id
  used_as_global_option_in_poll_id
  vote_ids
  content_object_id
  meeting_id

// Group B
  yes
  no
  abstain
```

## Basic _see_ property:
The user can _see_ an option if the user can see the linked poll.

## Group restrictions

Group A: The user can _see_ the option.

Group B: The user can _manage_ the linked poll or `poll/state` is `published`.

Group B: Depends on `poll/state`:
- `published`: Accessible if the user can _see_ the option.
- `finished`: Accessible if the user can _manage_ the linked poll.
- others: Not accessible for anyone.
