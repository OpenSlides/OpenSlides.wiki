## General structure

The projector system is split into two parts:
1. Controlling, what is projected. See [[Projection]].
2. Getting data for some projectors. This is done by the projector service

## Projector service

From a top view, the client requests data for some projectors. The projector services uses the same streaming-response technology as the autoupdate services and provides the Client with initial data for all requested projectors and also updates for each projector, if the projected content changes (The actual content or the thing which is projected).

The clients sends a request to `/system/projector/projectors` with the query `ids` and a list of projector ids (example: `/system/projector/projectors?ids=2` or `/system/projector/projectors?ids=1,4,12`).

> *Optional*: The projector service can check, if all projectors belong to the same meeting and return an error if not. This may be helpful for internal optimizations.

If the status is not 200 (wrong ids, ...) an error response analog to the autoupdate service is expected: An object with the key `error` (e.g. `{"error": "some message"}`).

The format the client expects is given by the `Projectors` interface:
```
Interface ProjectionData {
    data: object;

    content_object_id: Fqid;
    stable: boolean;
    type?: string;
    options?: object;
}

Interface ProjectionError {
    error: string;

    content_object_id?: Fqid;
    stable?: boolean;
    type?: string;
    options?: object;
}

Interface Projectors {
    [projector_id: number]: {
        [projection_id: number]: ProjectionData|ProjectionError|null;
    }
}
```
For each projector and each current projection (`projector/current_projection_ids`) a `ProjectionData` object is created. The fields `id`, `content_object_id`, `stable`, `type` and `options` are copied from the projection into the object. If everything is well `data` contains an JOSN-Object with the slide data.

On errors the key `error` can contain a message. The `id` is still required, but other fields are not (e.g. maybe the field `content_object_id` is invalid).

The double-object format for the client is chosen to send partial updates for each projector:
- If a projector has to current projections and one is changed, only this one can be send to the client
- If a current projection gets removed (something was unprojected), `null` must be send to inform the client about the removal of the slide
- On initial connection all current projections has to be included.
- Newly added current projections can simply be send to the client.

## Projections
For each projection a slide must be rendered. Which slide to render depends on the `content_object_id` and `type` of the projection.

There are multiple slides:
- `agenda_item`
- `agenda_item_list` (*)
- `assignment`
- `current_list_of_speakers` (*)
- `current_speaker_chyron` (*)
- `list_of_speakers`
- `mediafile`
- `motion`
- `motion_block`
- `poll`
- `projector_countdown`
- `projector_message`
- `topic`
- `user`

Given a `content_object_id` and `type` the collection of the content object has to be checked. If the collection is not `meeting`, the slide with the collection is chosen regardless of `type`.

The "special slides" marked with `(*)` belong to the collection `meeting`. The `type` is used to get the slide (E.g. if the projection is `{...content_object_id: meeting/3, type: "agenda_item_list"...})` the agenda item list slide is chosen). The type must have one of the special slide names as the value and cannot be empty or a "normal" slide.

## Slidedata

TODOs:
- motion slide is only halfway done.
- motion poll: https://github.com/OpenSlides/openslides3-autoupdate-service/blob/b3d521c2a9f052efde880c2026ed92fd79360d44/internal/apps/motion/projector.go#L249
- assignment poll: https://github.com/OpenSlides/openslides3-autoupdate-service/blob/b3d521c2a9f052efde880c2026ed92fd79360d44/internal/apps/assignment/projector.go#L68

See [[Projector-System#special-functions]] for some functions shared withing multiple slides to render data.

### `agenda_item_list`
The slide contains a list of agenda items of the meeting.
```
{
    items: <agenda items as a flat tree>
}
```
The agenda (tree) is represented as a list (flat tree) of agenda items. An agenda item is represented by
```
{
    title_information: get_title_information(<agenda_item/content_object_id>),
    depth: depth
}
```
The depth is the depth in the tree. root items have a depth of 0.

Not all agenda items are included in the flat tree:
- If an agenda item is hidden (`agenda_item/is_hidden`) it is excluded.
- If `only_main_items` is given in the projection options and is `true`, only agenda items without a parent (depth 0) are included in the flat tree.
- If `meeting/agenda_show_internal_items_on_projector` is false, internal agenda items (`agenda_item/is_internal`) are excluded.

### `assignment`
```
{
    title: <assignment/title>,
    phase: <assignment/phase>,
    open_posts: <assignment/open_posts>,
    description: <assignment/description>,
    number_poll_candidates: <assignment/number_poll_candidates>,
    candidates
}
```
`candidates` is a list of user representations. The assignment candidates (`assignment/candidate_ids`) are sorted by `assignment_candidate/weight`). For each candidate `get_user_representation(<assignment_candidate/user_id>, <projection/meeting_id>)` is called.

### `current_list_of_speakers`
First, the current list of speakers must be found. Get the *reference projector* of the meeting (follow `projector/meeting_id`→`meeting/reference_projector_id`). Iterate over all `current_projection_ids` of the reference projector. If a `projection/content_object_id` has a `list_of_speakers_id` field with a valid id this one is the current list of speakers. The search is aborted on the first hit.

If no current list of speakers exists, return `{}`. Else use the same code as for the `list_of_speakers` slide to render the slide data for the current list of speakers.

### `current_speaker_chyron`
```
{
    background_color: <the value of projector/chyron_background_color>,
    font_color: <the value of projector/chyron_font_color>,
    current_speaker: <user_id ? get_user_representation(<user_id>, <projection/meeting_id>) : ''>
}
```
To get the current list of speaker, see `current_list_of_speakers`. From this list get the current speaker (see [[List of speakers]]). The `user_id` of the current speaker is used to render the field `current_speaker`. If there is no current list of speaker or not current speaker, leave the `current_speaker` field empty or omit it.

### `list_of_speakers`
Given a list of speakers id this data must be rendered:
```
{
    waiting,
    current,
    finished,
    closed: <list_of_speakers/closed>,
    title_information: get_title_information(<list_of_speakers/content_object_id>)
}
```

`waiting` and `finished` hold an array of _speakers_ as well as `current` contains an optional _speaker_ (else `null`). A _speaker_ (given by the id) is formatted in this way:
```
{
    user: get_user_representation(<speaker/user_id>, <projection/meeting_id>),
    marked: <speaker/marked>,
    point_of_order: <speaker/point_of_order>,
    weight: <speaker/weight>,
    end_time: <speaker/end_time>
}
```

All speakers of the list of speakers are categorized into `waiting`, `current` and `finished` as described in [[List of speakers]]. The waiting speakers are sorted by their `weight` and the finished speakers by `end_time`. The amount of speaker in `waiting` must be limited to `meeting/list_of_speakers_amount_next_on_projector`, if `meeting/list_of_speakers_amount_next_on_projector` is >= 0 (-1 disables the limiting). The amount of `finished` must be limited to `meeting/list_of_speakers_amount_last_on_projector`, if `meeting/list_of_speakers_amount_last_on_projector` is >= 0 (-1 disables the limiting).

### `mediafile`
```
{
    id: <mediafile/id>,
    mimetype: <mediafile/mimetype>
}
```

### `motion`
TODO: There are many fields missing
```
{
    title: <motion/title>,
    number: <motion/number>,
    amendment_paragraphs,
    base_statute,
    lead_motion,
    change_recommendations,
    amendments,
    submitters,
    show_sidebox: <motion/meeting_id -> meeting/motions_enable_sidebox_on_projector>,
    line_length: <motion/meeting_id -> meeting/motions_line_length>,
    preamble: <motion/meeting_id -> meeting/motions_preamble>,
    line_numbering: <motion/meeting_id -> meeting/motions_default_line_numbering>,
    show_referring_motions
}
```
- `amendment_paragraphs`: A mapping of template replacement to template value (e.g.`{"2": "A text", "5": "Another text"}`)
- `base_statute`: If `motion/statute_paragraph_id` is set, set this field to
  ```
  {
      title: <motion_statute_paragraph/title>,
      text: <motion_statute_paragraph/text>
  }
  ```
  This field must not be given if there is not statute paragraph.
- `lead_motion`:`motion/lead_motion_id` is set, set this field to
  ```
  {
      title: <motion/title>,
      number: <motion/number>,
      text: <motion/text>
  }
  of the lead motion. If there is not lead motion, this field must not be given.
- `change_recommendations`: Map all *internal* (`motion_change_recommendation/internal != true`) change recommendations of `motion/change_recommendation_ids` to
  ```
  {
      rejected: <motion_change_recommendation/rejected>,
      type: <motion_change_recommendation/type>,
      other_description: <motion_change_recommendation/other_description>,
      line_from: <motion_change_recommendation/line_from>,
      line_to: <motion_change_recommendation/line_to>,
      text: <motion_change_recommendation/text>,
      creation_time: <motion_change_recommendation/creation_time>
  }
  ```
- `amendments`: Map each amendment id in `motion/amendment_ids` to
  ```
  {
      id: <motion/id>,
      title: <motion/title>,
      number: <motion/number>,
      amendment_paragraphs,
      merge_amendment_into_final,
      merge_amendment_into_diff
  }
  ```
  with these fields:
  * `amendment_paragraphs`: Same as for the main motion: A mapping of template replacement to template value.
  * `merge_amendment_into_final`: `"do_merge"`, if the `motion/state_id -> motion_state/merge_amendment_into_final` is `"do_merge"`, else `"undefined"`.
  * `merge_amendment_into_diff`: The first match wins:
    - `"undefined"`, if the `motion/state_id -> motion_state/merge_amendment_into_final` is `"do_not_merge"`.
    - `"do_merge"`, if the `motion/state_id -> motion_state/merge_amendment_into_final` is `"do_merge"`.
    - `"do_merge"`, if the `motion/recommendation_id` is set and `motion/recommendation_id -> motion_state/merge_amendment_into_final` is `"do_merge"`.
    - `"undefined"`.
- `submitters`: Map `motion/submitter_ids` to submitter objects (`user_id` and `weight?` is required) and sort them by `motion_submitter/weight`. Map each submitter to `get_user_representation(<motion_submitter/user_id>, <projection/meeting_id>)`.
- `show_referring_motions`: Must not be given, if `meeting/motions_show_referring_motions` is false. If it is true, map the list of motion ids in `motion/referenced_in_motion_recommendation_extension_ids` to `get_title_information(motion/<id>)`.

### `motion_block`
```
{
    title: <motion_block/title>,
    motions,
    referenced
}
```

`motions` is an array of motion representations. `referenced` maps fqids to the title information. For each `motion_block/motion_ids` create an entry in `motions`:

```
{
    title: <motion/title>,
    number: <motion/number>,
    agenda_item_number: <motion/agenda_item_id -> agenda_item/item_number>,
    recommendation,
    recommendation_extension
}
```
If the motion has a recommendation (`motion/recommendation_id` is set):
- Fill `recommendation` with
  ```
  {
      recommendation_label: <motion_state/recommendation_label>,
      css_class: <motion_state/css_class>
  }
  ```
- If `motion_state/show_recommendation_extension_field` is true, set `recommendation_extension` to `motion/recommendation_extension`.
- For each fqid in `motion_state/recommendation_extension_reference_ids` set `referenced[<fqid>]` to `get_title_information(<fqid>)`.

### `poll`

TODO

### `projector_countdown`
```
{
    description: <projector_countdown/description>,
    running: <projector_countdown/running>,
    countdown_time: <projector_countdown/countdown_time>,
    warning_time: <projector_countdown/meeting_id -> meeting/projector_countdown_warning_time>
}
```

### `projector_message`
```
{
    message: <projector_countdown/message>
}
```

### `topic`
```
{
    title: <topic/title>,
    text: <topic/text>,
    agenda_item_number: <topic/agenda_item_id -> agenda_item/item_number>
}
```

### `user`
```
{
    user: get_user_representation(<id of projection/content_object_id>, <projection/meeting_id>)
}
```

## Special functions

### `get_user_representation(user_id, meeting_id)`
Given a user by its id, a string representing the user is returned. If the user has not one of `user/title`, `user/first_name` or `user/last_name` set, return `user/username`.

Get the `structure_level` of the user: If `user/structure_level_$<meeting_id>` is set, use this one. Else use `user/default_structure_level`.

Else, join all non-empty parts of `user/title`, `user/first_name`, `user/last_name` and `structure_level` in this order with a space (`" "`) to the final string.

### `get_title_information(fqid)`
The goal is to return an object with necessary information to present a title to the user in the client. The main content depends on the collection

The object always contains the key `collection` which must be set to the collection of the parameter `fqid`.

These collections provide this base object as title information (the `collection` needs to be merged into it later):
- `topic`:
    ```
    {
        title: <topic/title>,
        agenda_item_number: <motion/agenda_item_id> -> <agenda_item/item_number>
    }
    ```
- `assignment`:
    ```
    {
        title: <assignment/title>,
        agenda_item_number: <motion/agenda_item_id> -> <agenda_item/item_number>
    }
    ```
- `motion`:
    ```
    {
        title: <motion/title>,
        number: <motion/number>,
        agenda_item_number: <motion/agenda_item_id> -> <agenda_item/item_number>
    }
    ```
- `motion_block`:
    ```
    {
        title: <motion_block/title>,
        agenda_item_number: <motion/agenda_item_id> -> <agenda_item/item_number>
    }
    ```
- `mediafile`:
    ```
    {
        title: <mediafile/title>
    }
    ```
More collections might be added, if needed. Note: If a title information object from an unknown collection is requested, raise an error, so it gets noticed.
