## Fields

```
// Group A
  id
  title

// Group B
  internal

  motion_ids
  agenda_item_id
  list_of_speakers_id
  projection_ids
  meeting_id
```

## Basic _see_ property:
The user can _see_ a motion block if any of:
- The user has `motion.can_manage`
- The user has `motion.can_see` and the motion block has `internal` set to `false`.

## Group restrictions

Group A: Group B restrictions or the user can _see_ the list of speakers (`motion_block/list_of_speakers_id`) or agenda item (`motion_block/agenda_item_id`).

Group B: The user can _see_ the motion block.
