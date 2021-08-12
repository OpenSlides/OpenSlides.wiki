## Fields

```
// Group A
  id
  number
  title

// Group B
  origin_id
  derived_motion_ids
  all_origin_ids
  all_derived_motion_ids
  meeting_id

// Group C
  sequential_number
  text
  amendment_paragraph_$
  modified_final_version
  reason
  category_weight
  state_extension
  recommendation_extension
  sort_weight
  created
  last_modified

  lead_motion_id
  amendment_ids
  sort_parent_id
  sort_child_ids
  state_id
  recommendation_id
  recommendation_extension_reference_ids
  referenced_in_motion_recommendation_extension_ids
  category_id
  block_id
  submitter_ids
  supporter_ids
  poll_ids
  option_ids
  change_recommendation_ids
  statute_paragraph_id
  comment_ids
  agenda_item_id
  list_of_speakers_id
  tag_ids
  attachment_ids
  projection_ids
  personal_note_ids

// Group D
  number_value
```

## _See_ property
The user can _see_ a motion if:
- The user has `motion.can_see` in the meeting, and
- For each `restriction` in the motion's state `state/restriction` field:
  * If `restriction` is `"is_submitter"`: The user needs to be a submitter of the motion
  * Else (a permission string): The user needs the permission

## Group restrictions

Group A: Group B restrictions or the user can _see_ the list of speakers (`motion/list_of_speakers_id`) or agenda item (`motion/agenda_item_id`).

Group B: Group C restrictions or can _see_ a referenced motion in `motion/all_origin_ids` and `motion/all_derived_motion_ids`.

Group C: The user can _see_ the motion.

Group D: Never published to any user.
