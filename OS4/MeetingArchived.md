### Introduction
We want to archive meetings for historical reasons and a limited choice of active meetings. Also we want to have the possibility to limit the amount of active meetings.

### Model changes
- organization/limit_of_meetings:int
- organization/active_meetings:int readonly, tracked by changes in backend
- meeting/archived:boolean
- **missing:** restriction_modes for models.yml

### Impact on backend service
- changing of `organization/limit_of_meetings` is only allowed with OML-Level SUPERADMIN
- setting the `meeting/archived` flag to true is allowed with CML can_manage or users with a OML of can_manage_organization
- setting the `meeting/archived` flag to false again is only allowed with OML SUPERADMIN right
- Archived meetings cannot be changed by anyone, except the field `meeting/archived` by OML SUPERADMIN
- On changing the archived-flag of a meeting the readonly field organization/active_meetings will be updated
- Creating a new meeting is not allowed, if organization/limit_of_meetings > 0 and and organization/active_meetings >= organization/limit_of_meetings

### Impact on client service
- Archived meetings could be seen as usual, but could not be changed anyway, except the field `meeting/archived` by a user with OML SUPERADMIN right
- it is not possible to start a conference within an archived meeting
- views with choices of meetings should have a limitation to active meetings, where archived meetings are not eligible and vice versa

### Impact on autoupdate service
- On demand of client the list of meetings could be limited to active ones, maybe also to archived ones

### Other services
- There should be no impact