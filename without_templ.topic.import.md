## Payload
```
{
// required
  id: Id; // action worker id
  command: string; // import or abort
}
```

## Action
If command is *import*, check again for duplicates and import all *okay* entries with a bulk TopicCreate action.
If command is *abort*, remove the action worker.

## Permission
agenda_item.CAN_MANAGE