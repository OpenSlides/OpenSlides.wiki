## Fields

```
// Group A
  id: number
  title

// Group B
  text
  attachment_ids
  agenda_item_id
  list_of_speakers_id
  option_ids
  tag_ids
  projection_ids
  meeting_id
```

## Basic _see_ property:
The user can _see_ a topic, if the user has `agenda.can_see`.

## Group restrictions

Group A: Group B restrictions or the user can _see_ the list of speakers (`topic/list_of_speakers_id`) or agenda item (`topic/agenda_item_id`).

Group B: The user can _see_ the topic
