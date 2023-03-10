## Payload
```
{
// required
    data: {"title": string,
           "text": string,
           "agenda_comment": string,
           "agenda_duration": number,
           "agenda_type": number}[],
    meeting_id: Id, // id of the current meeting.
}
```
## Returns
```
id: Id // action_worker id to call for import or abort
result: {"okay": boolean,
         "error": string, // if okay is false
         "entry": {"title": string,
                   "text": string,
                   "agenda_comment": string,
                   "agenda_duration": number,
                   "agenda_type": number,
                   "meeting_id": Id}
         }[]
```

## Action
The data, which is enriched with the meeting_id, is saved in an action_worker. And the action_worker id and the preview data will are returned. For generating the preview data it is looked for errors or duplicates.

## Permission
TODO