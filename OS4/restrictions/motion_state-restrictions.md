## Fields

```
// Group A
  id
  name
  css_class
  restrictions
  allow_support
  allow_create_poll
  allow_submitter_edit
  set_number
  show_state_extension_field
  merge_amendment_into_final
  show_recommendation_extension_field

  next_state_ids
  previous_state_ids
  motion_ids
  motion_recommendation_ids
  workflow_id
  first_state_of_workflow_id
  meeting_id
```

## Basic _see_ property:
The user can _see_ a motion state if the user has `motion.can_see`.

## Group restrictions

Group A: The user can _see_ the motion state.
