## Payload
```
{
// required
    data: {
    title: string; //required
    //optional
    text: string;
    agenda_comment: string;
    agenda_duration: string; // internal type: number in minutes
    agenda_type: string;     // internal type: string[];
    meeting_id: Id;          // internal type: integer, id of the current meeting.
}
```
## Returns

Nothing special for this json_upload, see [common description](without_templ.preface_special_imports#general-format-of-the-result-send-to-the-client-for-preview) 

## Action
The data, which is enriched with the meeting_id, is saved in an action_worker. And the action_worker, id and the preview data are returned. For generating the preview data it is looked for errors or duplicates.

## Permission
Need `agenda_item.can_manage` in this meeting.