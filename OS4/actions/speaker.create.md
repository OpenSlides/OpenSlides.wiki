## Payload
```
{
// Required
    list_of_speakers_id: Id;
    user_id: Id;
// in feature_remove_template_fields this is replaced by:
    meeting_user_id: Id;  

// Optional
    speech_state: string;
    point_of_order: boolean;
    note: string;
    point_of_order_category_id: Id;
}
```

## Action
Two types of operation:
- *adding oneself* (`user_id` is the request user id):

  If it is:
  - not a point of order and
  - the list of speakers is closed and
  - the request user has not `list_of_speakers.can_manage`

  the request must be rejected due to a closed list. All other cases are allowed.

- *adding another user* (`user_id` is *not* the request user id) is allowed with conditions see under **Permissions**

There are many things to watch out for:
- Point of order speakers are only allowed, if `meeting/list_of_speakers_enable_point_of_order_speakers` is true.
- `note` is only allowed, if it `point_of_order` is true.
- `point_of_order_category_id` is only allowed and in this case required, if `point_of_order` is true and `meeting.point_of_order_category_enabled` is also true. This opens an alternative way to get the point-of-order-speakers sorted, see [[List-of-speakers#point-of-order]].
- If `meeting/list_of_speakers_present_users_only` is true, the user must be present (`user/present_in_meeting_ids`).
- The `weight` must be calculated as described in [[List-of-speakers#point-of-order]] with an eye to detail regarding point of order speakers.
- The given user must not be already waiting. It is allowed to have the user once as a normal speaker and once as a point of order speaker, but not two speakers of the same type.
- The user must belong to the meeting.
- `speech_state` can only be set to `pro` or `contra` if `meeting/list_of_speakers_enable_pro_contra_speech` is true
- `speech_state` can only be set to `contribution` if `list_of_speakers.can_manage` or `meeting/list_of_speakers_can_set_contribution_self` is true

This action uses the existing behavior if there is no `point_of_order_category_id` in the payload or meeting.point_of_order_category_enabled is false. Otherwise the new speaker will be insert after the last speaker of equal or lower ranking of the category.

## Permissions
- adding oneself: The request user needs `list_of_speakers.can_be_speaker`. Also see conditions above.
- adding another user: The request user needs `list_of_speakers.can_manage`.