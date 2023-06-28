## Payload
```
{
    // required
    text: string;
    rank: integer;
    meeting_id: Id;
}
```

## Action
Creates a `point_of_order_category` for the meeting `meeting_id`.

## Permissions
The user needs to have the `list_of_speakers.can_manage` of the meeting.