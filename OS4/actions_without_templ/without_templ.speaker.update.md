## Payload
```
{
// Required
    id: Id;

// Optional
    speech_state: string;
}
```

## Action
Updates the given speaker. This table shows the conditions needed to change `speech_state`. _X_ is a value for any of (None, contribution, pro, contra). The table state changes must be evaluated after the permission check since it sets the global frame for these checks.


| From         | To           | Conditions  |
| ------------ | ------------ | --------------------- |
| X            | X            | no change, no conditions -> allowed   |
| X            | contribution | `list_of_speakers.can_manage` or `meeting/list_of_speakers_can_set_contribution_self` is true |
| X            | pro/contra   | `meeting/list_of_speakers_enable_pro_contra_speech` is true |
| contribution | None         | `list_of_speakers.can_manage` or `meeting/list_of_speakers_can_set_contribution_self` is true |
| pro/contra   | None         | `meeting/list_of_speakers_enable_pro_contra_speech` is true |

## Permissions
The request user needs either:
- `list_of_speakers.can_manage`
- `list_of_speakers.can_see` or `list_of_speakers.can_be_speaker` and the request user is the the speaker' user
