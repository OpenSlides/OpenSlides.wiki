### Introduction
We want to archive meetings for historical reasons and a limited choice of active meetings. Also we want to have the possibility to limit the amount of active meetings.

### Model changes
- organization/limit_of_meetings:int, a value < 1 means unlimited meetings, restriction_mode: B
- organization/active_meeting_ids:relation-list, tracked by changes in backend, restriction_mode: B
- meeting/is_active_in_organization_id:backrelation to organization/active_meeting_ids, restriction_mode: A

### Impact on backend service [Backend side's to do Issue](https://github.com/OpenSlides/openslides-backend/issues/899)
- [x] generate new models.py depending on [PullRequest6205](https://github.com/OpenSlides/OpenSlides/pull/6205)
- [x] archiving and unarchiving is made by actions meeting.archive and meeting.unarchive
- [x] changing of organization/limit_of_meetings is only allowed with OML-Level SUPERADMIN
- [x] archive a meeting is allowed with CML can_manage or OML can_manage_organization rights
- [x] get back the archived meeting is only allowed with OML SUPERADMIN right
- [ ] **All** data in an archived meeting cannot be changed by anyone, even OML SUPERADMIN has to use action meeting.unarchive.
- [ ] Cascading delete actions from external objects could change data in archived meetings
- [x] On changing the is_active_in_organization_id-flag of a meeting the backward relation-list-field organization/active_meetings will be updated as usual
- [ ] Creating a new meeting is not allowed, if organization/limit_of_meetings > 0 and and organization/active_meetings >= organization/limit_of_meetings
- [ ] don't return archived meetings by presenter "get_forwarding_meetings", so we can't choose the archived meeting for forwarding
- [ ] limit_of_meetings must also be checked when importing, cloning meetings or crate them from template.
- [x] creating a meeting sets the field is_active_in_organization_id to the current organization's id => see meeting/test_create.py test_create_simple
- [ ] don't count archived meetings on rights scope

### Impact on client service, see [Client side's to do Issue465](https://github.com/OpenSlides/openslides-client/issues/465)
- Archived meetings could be seen as usual, but could not be changed anyway. To unarchive it use action meeting.unarchive.
- An active meeting can be set to archived by calling action meeting.archive with CML can_manage or users with a OML of can_manage_organization 
- it is not possible to start a conference within an archived meeting
- views with choices of meetings should have a limitation to active meetings, where archived meetings are not eligible and vice versa. On organization level you could use the `active_meeting_ids`-field.

### Impact on autoupdate service
- There is nothing to do. The client could ask for the organization/active_meeting_ids-field to get all of them without filtering.

### Other services
- There should be no impact
