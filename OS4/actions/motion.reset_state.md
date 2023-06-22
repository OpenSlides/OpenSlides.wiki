## Payload
```
{ id: Id; }
```

## Action
Resets the state to the workflow's first state. Note that the same logic for `motion/number` is executed as in [[motion.set_state]].

If `set_workflow_timestamp` is set in the new state of the motion and `workflow_timestamp` is empty in the motion, it should be set to the current timestamp.

## Permissions
The request user needs `motion.can_manage_metadata`.
