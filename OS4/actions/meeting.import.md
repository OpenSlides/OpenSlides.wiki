## Payload
```
{
  committee_id: Id;
  meeting: File; // JSON file with Object<MeetingImportData>
}
```

## Action

Import one meeting from a file. The file must only contain exactly one meeting.
- All previously used IDs (i.e motion sequential number) will be replace with new valid fqids
- link to committee (`meeting/committee_id` and `committee/meeting_ids`)
- Imported usernames will be checked for uniqueness and adjusted in the case of collisions.
- All previously set user passwords will be replaced
- `meeting/enable_anonymous` will be disabled
- `meeting/imported_at` hints if and when the meeting was imported.
- The request user is assigned to the admin group.
- meeting.is_active_in_organization_id is set
- It has to be checked, whether the organization.limit_of_meetings is unlimited(=0) or lower than the active meetings in organization.active_meeting_ids, if the new meeting is not archived (`is_active_in_organization_id` is set)


## Permissions
The user must be the committee manager of the given committee.

### Info
Following example outlines the meeting file: [MeetingImportData](https://gist.github.com/FinnStutzenstein/bca70b38c3aaf7370bdce29e1aee880f)