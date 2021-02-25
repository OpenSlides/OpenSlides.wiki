## Payload
```
{
// Required
    meeting_id: Id;
    title: string;

// Optional
    description: string;
    default_time: number;
}
```

## Action

Creates a new projector countdown. The `title` must be unique within the meeting.

## Permissions

The request user needs `projector.can_manage`.
