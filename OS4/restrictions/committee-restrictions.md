## Fields

```
// Group A
  id
  name
  description

  meeting_ids
  template_meeting_id
  default_meeting_id
  user_ids
  organization_tag_ids
  organization_id

// Group B
  forward_to_committee_ids
  receive_forwardings_from_committee_ids
```

## Basic _see_ property:
The user must be in `committee/user_ids` or have the OML `can_manage_organization` or higher.

## Group restrictions

Group A: The user can _see_ the committee.

Group B: The user must have the OML `can_manage_organization` or higher.
