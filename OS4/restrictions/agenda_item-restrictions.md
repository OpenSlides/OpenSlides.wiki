## Fields

```
// Group A
  id
  item_number
  closed
  type
  is_internal
  is_hidden
  level
  weight

  content_object_id
  parent_id
  child_ids
  tag_ids
  projection_ids
  meeting_id

// Group B
  duration

// Group C
  comment
```

## _See_ property
The user can _see_ an agenda item if any of:
- The user has `agenda_item.can_manage` in the meeting
- The user has `agenda_item.can_see_internal` in the meeting and the item has `is_hidden` set to `false`.
- The user has `agenda_item.can_see` in the meeting and the item has `is_hidden` and `is_internal` set to `false`.

## Group restrictions

Group A: The user can _see_ the agenda item

Group B: Group A restrictions and the user has `agenda_item.can_see_internal`

Group C: Group A restrictions and the user has `agenda_item.can_manage`
