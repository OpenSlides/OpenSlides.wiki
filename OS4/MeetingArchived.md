### Introduction
We want to archive meetings for historical reasons and a limited choice of active meetings. Also we want to have the possibility to limit the amount of active meetings.

### Model changes
- organization/limit_of_meetings:int, restriction_mode: B
- organization/active_meetings:relation-list, tracked by changes in backend, restriction_mode: B
- meeting/is_active:backrelation to organization/active_meetings, restriction_mode: A

### Impact on backend service
- changing of `organization/limit_of_meetings` is only allowed with OML-Level SUPERADMIN
- setting the `meeting/is_active` to `None`, i.e. not active is allowed with CML can_manage or users with a OML of can_manage_organization
- setting the `meeting/is_active` to `organization/1` again is only allowed with OML SUPERADMIN right
- Archived meetings cannot be changed by anyone, except the field `meeting/is_active` by OML SUPERADMIN
- On changing the is_active-flag of a meeting the backward relation-list-field organization/active_meetings will be updated as usual
- Creating a new meeting is not allowed, if organization/limit_of_meetings > 0 and and organization/active_meetings >= organization/limit_of_meetings

### Impact on client service
- Archived meetings could be seen as usual, but could not be changed anyway, except the field `meeting/is_active` by a user with OML SUPERADMIN right
- An active meeting can be set to archived by setting field `is_active``to null with CML can_manage or users with a OML of can_manage_organization 
- it is not possible to start a conference within an archived meeting
- views with choices of meetings should have a limitation to active meetings, where archived meetings are not eligible and vice versa

### Impact on autoupdate service
- There is nothing to do. The client could ask for the organization/active_meetings-field to get all of them without filtering.

### Other services
- There should be no impact