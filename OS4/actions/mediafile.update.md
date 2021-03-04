## Payload
```
{
\\ Required
    id: Id;

\\ Optional
    title: string;
    access_group_ids: Id[];
}
```

## Action
Updates the mediafile. `mediafile/inherited_access_group_ids` and `mediafile/is_public` must recalculated, if `access_group_ids` is given. See [[Mediafiles]].

## Permissions
The request user needs `mediafile.can_manage`.
