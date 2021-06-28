## Fields

```
// Group A
  id
  title

// Group B
  is_directory
  filesize
  filename
  mimetype
  pdf_information
  create_timestamp
  is_public

  inherited_access_group_ids
  access_group_ids
  parent_id
  child_ids
  list_of_speakers_id
  projection_ids
  attachment_ids
  meeting_id

  used_as_logo_$_in_meeting_id
  used_as_font_$_in_meeting_id
```

## Basic _see_ property:
The user can _see_ a mediafile, if any of:
- The user is an admin of the meeting
- The user can see the meeting and `used_as_logo_$_in_meeting_id` or `used_as_font_$_in_meeting_id` is not empty.
- The user has `projector.can_see` and there exists a `mediafile/projection_ids` with `projection/current_projector_id` set.
- The user has `mediafile.can_see` and either:
  * `mediafile/is_public` is true, or
  * The user has groups in common with `meeting/inherited_access_group_ids`.

## Group restrictions

Group A: Group B restrictions or the user can _see_ the list of speakers (`mediafile/list_of_speakers_id`).

Group B: The user can _see_ the mediafile.
