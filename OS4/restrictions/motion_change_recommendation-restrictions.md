## Fields

```
// Group A
  id
  rejected
  internal
  type
  other_description
  line_from
  line_to
  text
  creation_time

  motion_id
  meeting_id
```

## Basic _see_ property:
The user can _see_ a motion change recommendation if any of:
- The user has `motion.can_manage`
- The user has `motion.can_see` and the motion change recommendation has `internal` set to `false`.

## Group restrictions

Group A: The user can _see_ the motion change recommendation.
