TODO: This is work in progress!

## Fields
```
// Group A (Fields needed to build a full_name)
  id
  username
  title
  first_name
  last_name
  default_structure_level
  structure_level_$
  is_physical_person

  number_$
  about_me_$
  vote_weight_$
  default_vote_weight
  group_$_ids
  committee_ids
  committee_$_management_level
  organization_management_level
  is_present_in_meeting_ids

// Group B
  gender
  email

  is_active
  default_number
  last_email_send
  comment_$

  speaker_$_ids
  personal_note_$_ids
  supported_motion_$_ids
  submitted_motion_$_ids
  poll_voted_$_ids
  option_$_ids
  vote_$_ids
  vote_delegated_vote_$_ids
  assignment_candidate_$_ids
  projection_$_ids
  vote_delegated_$_to_id
  vote_delegations_$_from_ids
  meeting_ids

  default_password
  can_change_own_password
  is_demo_user

// Group
  password
```


## Basic _see_ property:
The user Y can _see_ a user X, if any of:
- Y has the OML `can_manage_users` or higher.
- There exists a committee where Y has the CML `can_manage` and X is in `committee/user_ids`.
- There exists a meeting where Y has `user.can_see` and X is in `meeting/user_ids`.
- There is a related object:
  * There exists a motion which Y can see and X is a submitter/supporter.
  * There exists an option which Y can see and X is linked in the option.
  * There exists an assignment candidate which Y can see and X is the linked user.
  * There exists a speaker which Y can see and X is the linked user.
  * There exists a poll where Y can see the `poll/voted_ids` and X is part of that list.

## Group restrictions

Group A: The user X  can _see_ the user Y or X==Y.

Group B

Group B: The user can _see_ the meeting.
