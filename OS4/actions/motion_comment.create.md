## Payload
```
{
// Required
    comment: HTML;
    motion_id: Id;
    section_id: Id;
}
```

## Action
Creates a new comment. The comment section and motion must belong to the same meeting. `(motion_id, section_id)` must be unique.

## Permissions
The request user must have `motion.can_see` and needs to be in at least one of the groups in `motion_comment_section/write_group_ids`. Note that the meeting admin is implicit in these groups.
