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
    about_me: HTML;
    comment: HTML;

//    vote_delegated_to_id: Id;
//    vote_delegations_from_ids: Id[];
}
```

## Action
The action creates a meeting_user item.

## Permissions
The request user needs `user.can_manage`.