## Fields

```
// Group A
  id
  name
  weight

  comment_ids
  read_group_ids
  write_group_ids
  meeting_id
```

## Basic _see_ property:
The user can _see_ a motion comment section if any of:
- The user has `motion.can_see` and has at least one group in common with `motion_comment_section/read_group_ids`
- The user has `motion.can_manage`.

## Group restrictions

Group A: The user can _see_ the motion comment section.
