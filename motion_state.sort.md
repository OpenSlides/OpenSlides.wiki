## Payload

```json
{
    workflow_id: Id;
    tree: TreeIdNode[];
}
```

## Interface

```json
TreeIdNode {
    id: Id;
    children: TreeIdNode[];
}
```

## Action

This action sets the `weight`-field of each motion_state in a specified workflow according to the sent `tree`. The first item gets the lowest weight, whereover the last item gets the highest weight.
The sent `tree` must include every motion_state in the specified workflow.

## Permission

A user needs at least `motion.can_manage`.