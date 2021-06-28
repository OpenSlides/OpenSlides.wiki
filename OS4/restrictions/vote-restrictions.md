## Fields

```
// Group A
  id
  weight
  value

  option_id
  user_id
  delegated_user_id
  meeting_id

// Group B
  user_token
```

## Basic _see_ property:
The user can _see_ a vote if any of:
- The associated `poll/state` is `published`.
- The user can _manage_ the associated poll.
- The user's id is equal to `vote/user_id`.
- The user's id is equal to `vote/delegated_user_id`.

## Group restrictions

Group A: The user can _see_ the vote.

Group B: Depends on `poll/state`:
- `published`: Accessible if the user can _see_ the vote.
- `finished`: Accessible if the user can _manage_ the associated poll.
- others: Not accessible for anyone.
