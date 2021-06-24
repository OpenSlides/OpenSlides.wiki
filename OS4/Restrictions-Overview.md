Models are restricted by the server before sending them to the client. The models are individually restricted based on the requesting user. Every collection defined a _see_ property, which must be true to receive a model. If it is false, this model is completely removed and not send to the client.

The `id` field of a model must be coupled to the basic see property. This allows to query the `id` field to decide, if a requesting client is allowed to see the object. The restricter service also restricts relations: Ids of models the requesting client can not see are removed.

## Restrictions per collection:

- [[Agenda item|agenda_item-restrictions]]
- [[Meeting|meeting-restrictions]]
- [[Motion|motion-restrictions]]
- [[Organization|organization-restrictions]]
- [[Organization tags|organization_tags-restrictions]]
- [[Personal note|personal_note-restrictions]]
- [[Resource|resource-restrictions]]
- [[Tag|tag-restrictions]]
- [[Topic|topic-restrictions]]
- [[User|user-restrictions]]
