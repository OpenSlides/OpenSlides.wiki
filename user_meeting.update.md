## Notice

This action is part of the remove template fields feature.
(See branch **feature_remove_template_fields**)

## Payload
```
{
// Required
    id: Id;

// Optional
// Group B
    number: string;
    structure_level_ids: Id[];
    vote_weight: decimal;
    about_me: HTML;
    comment: HTML;

    vote_delegated_to_id: Id;
    vote_delegations_from_ids: Id[];
}
```
## Action
Updates a user_meeting.

## Permissions
The request user needs `user.can_manage`.

