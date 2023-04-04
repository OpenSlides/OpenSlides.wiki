## Payload
```
{
// required
  id: Id; // action worker id
  import: boolean; // True -> import, False -> abort
}
```

## Action
If `import` is True, check again for duplicates and import all *okay* entries with a bulk TopicCreate action.
And remove the action worker on success.
If `import` is False, remove the action worker.

## Permission
agenda_item.CAN_MANAGE