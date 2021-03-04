## Payload
```
{ id: Id; }
```

## Action
Deletes the comment.

## Permissions
The request user must have `motion.can_see` and needs to be in at least one of the groups in `motion_comment_section/write_group_ids` of the section of the comment. Note that the meeting admin is implicit in these groups.
