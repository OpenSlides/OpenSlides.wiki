## Payload

Payload:
```
{
    // Required
    option_id: Id
    entries: [{
        user_id: Id,
        weight: number
    }]
}
```

## Action
Internal action. It gets the meeting_id from the option_id, creates poll candidates for the entries and creates a poll_candidate_list. 
