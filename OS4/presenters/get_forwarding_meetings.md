# Payload

```
{
    meeting_id: Id
}
```

# Returns

```
[
    {
        id: Id
        name: string
        default_meeting_id: Id
        meeting: [{id: Id, name: string}, ...]
    },
    ...
]
```
or `{ok: False}` on errors

# Logic

If the user does not have `motion.can_manage` in the given meeting, an error is returned. 
If the given meeting is archived or there is no committee, an exception will be thrown and an error is returned.

The relation `meeting/committee_id` -> `committee/forward_to_committee_ids` is followed. A list is returned. Every committee in `committee/forward_to_committee_ids` generates one entry:

For each meeting in the committee it is checked wheater the request user has `motion-can_create` in this meeting. All those meetings are collected in a list represented by `{id: <meeting/id>, name: <meeting/name>}`. For the committee, this object is created:
```
{
    id: <committee/id>,
    name: <committee/name>,
    default_meeting_id: <committee/default_meeting_id>
    meetings: <List of meetings>
}
```
A list of these objects is returned to the caller.
