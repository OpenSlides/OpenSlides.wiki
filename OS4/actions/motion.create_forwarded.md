## Payload
```
{
// Required
    meeting_id: Id;
    title: string;
    text: HTML;
    origin_id: Id;

// Optional
    reason: HTML;
}
```

## Action
Creates a new motion. This action is very similar to [[motion.create]] but very restricted in it's inputs.

`origin_id` is an id of another motion (potentially not from this meeting!) referred to as the _origin motion_. The given motion is forwarded from the meeting of the _origin motion_ (A) to the given meeting (by `meeting_id` in the payload) (B). It must be checked, that `B/committee_id` is included in `A/committee_id -> committee/forward_to_committee_ids`.

The motion is created with all special rules for [[motion.create]]: The state/workflow must be set, A list of speakers must be created, and so on. There is one little catch: If the given meeting has `meeting/motions_reason_required` set it is ok for `reason` to be empty. It is just not checked.

The original motion require to be updated as well:
* The unique `id` of the newly created motion has to be linked to the _origin motion_s `derived_motion_ids` field.
** Deleting the newly created motion has to ensure that the corresponding entry was removed from the _origin motion_s `derived_motion_ids` field

* The unique `id` of **both** the newly created motion **and** the _origin motion_ have to be linked in their `forwarding_tree_motion_ids` field
** Deleting one of the motions should update the left `forwarding_tree_motion_ids` field accordingly.

## Permissions
The request user needs `motion.can_create` in the given meeting. The request user additionally needs `motion.can_manage` in the meeting of the _origin motion_.
