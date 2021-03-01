## Payload
```
{ id: Id; }
```

## Action

Resets the state to the workflow's first state. Note that the same logic for `motion/number` is executed as in [[motion.set_state]].

## Permissions

The request user needs `motion.can_manage_metadata`.
