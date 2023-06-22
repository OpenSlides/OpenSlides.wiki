## Payload
```
{
// Required
    id: Id;

// Optional
    title: string;
    number: string;
    text: HTMLStrict;
    reason: HTMLStrict;
    amendment_paragraph_$: {
        [paragraph_number: number]: HTMLStrict
    };
    modified_final_version: HTMLStrict;
    state_extension: string;
    recommendation_extension: string;
    category_id: Id;
    block_id: Id;
    supporter_ids: Id[];
    tag_ids: Id[];
    attachment_ids: Id[];
    workflow_id: Id;
    start_line_number: int;
    created: timestamp;
}
```

## Action
The timestamp `last_modified` must be updated. If `workflow_id` is given, the state is reset to the
first state of the workflow. The same logic as in [[motion.set_state]] is executed to update the
field number or `workflow_timestamp`, if needed. `created` will be set automatically in `motion.create`, but
can be changed manually here.

## Permissions
The request user must have `motion.can_manage` or `motion.can_manage_metadata` or be a submitter of this motion and the motion's state must have `allow_submitter_edit` set to true.

If the request user does not have `motion.can_manage`, the fields in the payload are restricted with a whitelist. These fields are contained, if:
- the request user is a submitter of this motion and the motion's state has `allow_submitter_edit` set to true:
    * `title`
    * `text`
    * `reason`
    * `amendment_paragraph_$`
- the request user has `motion.can_manage_metadata`:
    * `category_id`
    * `block_id`
    * `origin`
    * `supporters_id`
    * `recommendation_extension`
    * `start_line_number`
    * `tag_ids`
    * `state_extension`
    * `created`
