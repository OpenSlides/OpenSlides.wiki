## Fields

```
// Group A
  id
  title

// Group B
  description
  open_posts
  phase
  default_poll_description
  number_poll_candidates

  candidate_ids
  poll_ids
  agenda_item_id
  list_of_speakers_id
  tag_ids
  attachment_ids
  projection_ids
  meeting_id
```

## Basic _see_ property:
The user can _see_ an assignment, if the user has `assignment.can_see`.

## Group restrictions

Group A: Group B restrictions or the user can _see_ the list of speakers (`assignment/list_of_speakers_id`) or agenda item (`assignment/agenda_item_id`).

Group B: The user can _see_ the assignment.
