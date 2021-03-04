## Payload
```
{
    ids: Id[]
    parent_id: Id | null;
    meeting_id: Id;
}
```

## Action
All mediafiles with `ids` should be added as childs to `parent_id`. If `parent_id` is `null`, they are added to the root layer. Attention: With this operation it must be ensured, that no cycles are formed. `parent_id` must be a directory, if given.

## Permissions
The request user needs `mediafile.can_manage`.
