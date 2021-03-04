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

TODO: This is not complete. All slides can be adopted form the [os3-autoupdate-service](https://github.com/OpenSlides/openslides3-autoupdate-service) and just modified to accept the new fields.

In some slides users must be shown. It is always a string representation of the user which the projector directly shows: On how to create this user string based on user data see https://github.com/OpenSlides/openslides3-autoupdate-service/blob/master/internal/apps/user/projector.go#L43

### `agenda_item`

### `agenda_item_list`

### `assignment`

### `current_list_of_speakers`
First, the current list of speakers must be found. Get the *reference projector* of the meeting (follow `projector/meetind_id`->`meeting/reference_projector_id`). Iterate over all `current_projection_ids` of the reference projector. If a `projection/content_object_id` has a `list_of_speakers_id` field with a valid id this one is the current list of speakers. The search is aborted on the first hit.

If no current list of speakers exists, return `{}`. Else use the same code as for the `list_of_speakers` slide.

### `current_speaker_chyron`
```
{
    background_color: <the value of projector/chyron_background_color>,
    font_color: <the value of projector/chyron_font_color>,
    current_speaker: <the user string of the current speaker>, 
}
```
To get the current list of speaker, see `current_list_of_speakers`. From this list get the current speaker (`begin_time!=null` and `end_time==null`) and use it's string representation. If there is no current list of speaker or not current speaker, leave the `current_speaker` field empty or omit it.

### `list_of_speakers`:
```
{
    title: <the title of the content object>,
    waiting: speakers_waiting,
    current: current_speaker,
    finished: speakers_finished,
    closed: <list_of_speakers/closed>,
    content_object_collection: <collection of content_object_id>,
    title_information: title_information,
}
```
For most parts see https://github.com/OpenSlides/openslides3-autoupdate-service/blob/master/internal/apps/agenda/projector.go#L203

The `title_information` is a bit different as in OS3: Ift is not present is the model data and datastore. It must be created by the projector service:

A function is needed taking a Fqid. For each collection that can be a content object of a list of speakers ([valid content objects](https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/models.yml#L1079)) the function must calculate the _title information_ of this object.

### `mediafile`

### `motion`

### `motion_block`

### `poll`

### `projector_countdown`

### `projector_message`

### `topic`

### `user`
```
{
    user: <the user string>
}
```
