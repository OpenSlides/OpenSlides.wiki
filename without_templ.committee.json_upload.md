## Payload
```
{
// required
    data: {
      name: string,    // required 
      description: string,
      forward_to_committees: string[],  // names of committees to forward to, info: new, done
      organization_tags: string[],      // info: new, done
      committee_managers: string[],      // usernames, info: done, warning
      meeting_name: string,             // meeting name, will always be created
      start_time: date,                 // meeting start yyyy-mm-dd
      end_time: date,                   // meeting end yyyy-mm-dd
      meeting_admins: string[],         // usernames, states: done, warning
      meeting_template: string,         // name of meeting that will be used as template, state: done, warning
}
```
## Return value

Besides the usual headers as seen in payload (name, type, is_list). The fields with info are of type object.

The row state can be one of "new", "done" or "error". In case of error no import should be possible.

The statistics part of the result:
```
 Tags created: x
 Committees created: x
 Committees updated: x
 Additional committees have been created, because they are mentioned in the forwardings: x
 Meetings created without template: x
 Meetings copied from template: x
 Committee managers relations: x
 Meeting administrator relations: x
```
See [common description](without_templ.preface_special_imports#general-format-of-the-result-send-to-the-client-for-preview) 

## Action
The data will create or update committees. The committees will be identified by their exact name.
The fields `description`, `forward_to_committees` and `organization_tags` belong to committee and will be updated in an existing committee. This way you could add, but also remove forwardings and organization_tags.
The `committee_manager`-users will replace the list of existing committee managers.
Giving a `meeting_name` will always create a new meeting, if a `meeting_template` is given this will be used to copy from. 

The data, enriched with building some field values and a first new column "state" from row state (`update`, `create`, `error`), is saved in an action worker. The action worker, its id and the preview data (without the new status column) are returned. For generating the preview data it is looked for errors.

### User matching

The user matching for `committee_managers` and `meeting_admins` will be made only for users with existing usernames, which are unique. The `saml_id` will not be used for the search!

## Permission
Organization management level `can_manage_organization`