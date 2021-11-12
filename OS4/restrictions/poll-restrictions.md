## Fields

```
// Group A
  id
  description
  title
  type
  backend
  is_pseudoanonymized
  pollmethod
  state
  min_votes_amount
  max_votes_amount
  global_yes
  global_no
  global_abstain
  onehundred_percent_base
  entitled_users_at_stop

  content_object_id
  option_ids
  global_option_id
  entitled_group_ids
  projection_ids
  meeting_id

// Group B
  votesvalid
  votesinvalid
  voted_ids

// Group C
  vote_count

// Group D
  votescast
```

## _See_ property
If the user can _see_ a poll depends on the content object:
- `motion`: The user can see the linked motion
- `assignment`: The user can see the linked assignment.
- Other/no content object: The user can see the poll if he can see the meeting.

## _Manage_ property
If the user can _manage_ the poll depends on the content object:
- `motion`: The user needs `motion.can_manage_polls`.
- `assignment`: The user needs `assignment.can_manage`.
- Other/no content object: The user needs `poll.can_manage`.

## Group restrictions

Group A: The user can _see_ the poll.

Group B: Depends on `poll/state`:
- `published`: Accessible if the user can _see_ the poll.
- `finished`: Accessible if the user can _manage_ the poll.
- others: Not accessible for anyone.

Group C: The user can _manage_ the poll and it is in the started state.

Group D: Same as group B, but for `finished`: Accessible if the user can _manage_ the poll or the user has `list_of_speakers.can_manage`.
