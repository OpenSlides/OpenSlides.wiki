Models are restricted by the server before sending them to the client. The models are individually restricted based on the requesting user.

The `id` field of a model must be coupled to the basic see property. This allows to query the `id` field to decide, if a requesting client is allowed to see the object.

To see a relation-field, the user needs the permission for both sides of the relation. For `relation-list`-fields and `generic-relation-list`-fields, the restricter removes entries from the list, that the user can not see. For `relation`-fields and `generic-relation`-fields, the restricter removes the field, if the user can not see the corresponding field.

A user with the organization management level `superadmin` can see most fields. If the superadmin can not see a field, it is explicitly documented.

## Restrictions per collection:

- [[Agenda item|agenda_item-restrictions]]
- [[Assignment|assignment-restrictions]]
- [[Assignment candidate|assignment_candidate-restrictions]]
- [[Chat group|chat_group-restrictions]]
- [[Chat message|chat-message-restrictions]]
- [[Committee|committee-restrictions]]
- [[Group|group-restrictions]]
- [[List of speakers|list_of_speakers-restrictions]]
- [[Mediafile|mediafile-restrictions]]
- [[Meeting|meeting-restrictions]]
- [[Motion|motion-restrictions]]
- [[Motion block|motion_block-restrictions]]
- [[Motion category|motion_category-restrictions]]
- [[Motion change recommendation|motion_change_recommendation-restrictions]]
- [[Motion comment|motion_comment-restrictions]]
- [[Motion comment section|motion_comment_section-restrictions]]
- [[Motion state|motion_state-restrictions]]
- [[Motion statute paragraph|motion_statute_paragraph-restrictions]]
- [[Motion submitter|motion_submitter-restrictions]]
- [[Motion workflow|motion_workflow-restrictions]]
- [[Option|option-restrictions]]
- [[Organization|organization-restrictions]]
- [[Organization tags|organization_tag-restrictions]]
- [[Personal note|personal_note-restrictions]]
- [[Poll|poll-restrictions]]
- [[Projection|projection-restrictions]]
- [[Projector|projector-restrictions]]
- [[Projector countdown|projector_countdown-restrictions]]
- [[Projector message|projector_message-restrictions]]
- [[Resource|resource-restrictions]]
- [[Speaker|speaker-restrictions]]
- [[Tag|tag-restrictions]]
- [[Theme|theme-restrictions]]
- [[Topic|topic-restrictions]]
- [[User|user-restrictions]]
- [[Vote|vote-restrictions]]
