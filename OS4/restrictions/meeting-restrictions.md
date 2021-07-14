## Fields
```
// Group A
  id
  enable_anonymous
  name

// Group B
  welcome_title
  welcome_text

  description
  location
  start_time
  end_time

  jitsi_*
  enable_chat
  url_name
  template_for_committee_id

  conference_*

  applause_*

  projector_countdown_default_time
  projector_countdown_warning_time

  export_*
  agenda_*
  list_of_speakers_*
  motions_*
  motion_poll_*
  users_*
  assignments_*
  assignment_poll_*
  poll_*

  projector_ids
  all_projection_ids
  projector_message_ids
  projector_countdown_ids
  tag_ids
  agenda_item_ids
  list_of_speakers_ids
  speaker_ids
  topic_ids
  group_ids
  mediafile_ids
  motion_ids
  motion_comment_section_ids
  motion_category_ids
  motion_block_ids
  motion_workflow_ids
  motion_statute_paragraph_ids
  motion_comment_ids
  motion_submitter_ids
  motion_change_recommendation_ids
  motion_state_ids
  poll_ids
  option_ids
  vote_ids
  assignment_ids
  assignment_candidate_ids
  personal_note_ids
  chat_group_ids

  logo_$_id
  font_$_id

  committee_id
  default_meeting_for_committee_id
  organization_tag_ids
  present_user_ids
  user_ids
  reference_projector_id
  list_of_speakers_countdown_id:
  poll_countdown_id

  default_projector_$_id
  projection_ids

  default_group_id
  admin_group_id
```

## _See_ property
The user can _see_ a meeting, if the user is in `meeting/user_ids` or the user has the CML `can_manage` of the meeting's committee or the user has the OML `superadmin`.

## Group restrictions

Group A: Always visible to everyone.

Group B: The user can _see_ the meeting.
