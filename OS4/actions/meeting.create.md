## Payload
```
{
// Required
    committee_id: committee/meeting_ids;
    name: string;
    welcome_title: string;

// Optional, modified the template_for_committee_id relation
    set_as_template: boolean;

// Optional
    welcome_text: HTML;
    description: string;
    location: string;
    start_time: datetime;
    end_time: datetime;
    url_name: string;
    enable_anonymous: boolean;
    organization_tag_ids: Id[];
    user_ids: Id[];
}
```

## Action
When creating a meeting the following objects have to be created, too:
- Groups: `Default`, `Admin`, `Delegates`, `Staff`, `Committees`. The first one is set as `meeting/default_group_id`, the second one as `meeting/admin_group_id`. The permissions can be found in the [initial-data.json](https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docker/initial-data.json#L289)).
- Projector: One projector named `"Default projector"` must be created and set as `meeting/reference_projector_id`.
- All default projectors (`meeting/default_projector_$_id` [see here](https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/models.yml#L839)) must be set to the one projector
- Motion workflow and states: Create one workflow `"simple workflow"` which is set as `meeting/motions_default_workflow_id`, `meeting/motions_default_amendment_workflow_id` and `meeting/motions_default_statute_amendment_workflow_id`. Create four states (analog as in the [initial-data.json](https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docker/initial-data.json#L443)).
- The request user is assigned to the admin group.
- Two countdowns are created and set as `meeting/list_of_speakers_countdown` (name: "List of speakers countdown") and `meeting/voting_countdown` (name: "Voting countdown").

If `user_ids`  are given, it must be checked, that it is a subset of `committee/user_ids` and the request user is excluded. Each user is added to the meeting by being added to the default group. In every case, the request user is added to the admin group.

## Permissions
The user must be the committee manager of the given committee.
