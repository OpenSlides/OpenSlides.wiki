## Payload
```
{ id: Id; }
```

## Action
Resets the state to the workflow's first state. Note that the same logic for `motion/number` is executed as in [[motion.set_state]].

Also the field `created` must be reset: If `set_created_timestamp` is set in the new state of the motion, `created` should be overridden with the current timestamp. If it is not set, `created` must be set to `None`.

## Permissions
The request user needs `motion.can_manage_metadata`.
