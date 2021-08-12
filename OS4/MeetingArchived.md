### Introduction
We want to archive meetings for historical reasons and a limited choice of active meetings. Also we want to have the possibility to limit the amount of active meetings.

### Model changes
- organization/limit_of_meetings:int, a value < 1 means unlimited meetings, restriction_mode: B
- organization/active_meeting_ids:relation-list, tracked by changes in backend, restriction_mode: B
- meeting/is_active_in_organization_id:backrelation to organization/active_meeting_ids, restriction_mode: A

### Impact on backend service
- changing of `organization/limit_of_meetings` is only allowed with OML-Level SUPERADMIN
- setting the `meeting/is_active_in_organization_id` to `None`, i.e. not active is allowed with CML can_manage or users with a OML of can_manage_organization
- setting the `meeting/is_active_in_organization_id` to `1` again is only allowed with OML SUPERADMIN right
- Archived meetings cannot be changed by anyone, except the field `meeting/is_active_in_organization_id` by OML SUPERADMIN
- On changing the is_active_in_organization_id-flag of a meeting the backward relation-list-field organization/active_meeting_ids will be updated as usual
- Creating a new meeting is not allowed, if organization/limit_of_meetings > 0 and and len(organization/active_meeting_ids) >= organization/limit_of_meetings. Each limit_of_meetings < 1 means unlimited meetings.

### Impact on client service
- Archived meetings could be seen as usual, but could not be changed anyway, except the field `meeting/is_active_in_organization_id` by a user with OML SUPERADMIN right
- An active meeting can be set to archived by setting field `is_active_in_organization_id` to null with CML can_manage or users with a OML of can_manage_organization 
- it is not possible to start a conference within an archived meeting
- views with choices of meetings should have a limitation to active meetings, where archived meetings are not eligible and vice versa

### Impact on autoupdate service
- There is nothing to do. The client could ask for the organization/active_meeting_ids-field to get all of them without filtering.

### Other services
- There should be no impact