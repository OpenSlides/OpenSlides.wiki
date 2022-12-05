## Notice

This action is part of the remove template fields feature.
(See branch **feature_remove_template_fields**)

## Payload
```
{
// Required
    user_id: Id;
    meeting_id: Id;

// Optional
// Group A
    number: string;
    structure_level: string;
    vote_weight: decimal;
    comment: HTML;
    personal_note_ids: Id[];
    speaker_ids: Id[];
    supported_motion_ids: Id[];
    submitted_motion_ids: Id[];
    assignment_candidate_ids: Id[];
    projection_ids: Id[];
    chat_message_ids: Id[];
    vote_delegeted_vote_ids: Id[];
    vote_delegated_to_id: Id;
    vote_delegations_from_ids: Id[];

// Group B
    about_me: HTML;
}
```

## Action
The action creates a meeting_user item. `vote_delegated_to_id` and `vote_delegations_from_ids` have special checks, see user checks.

## Permissions
Group A: The request user needs `user.can_manage`.

Group B: The request user needs `user.can_manage` or must be the request user