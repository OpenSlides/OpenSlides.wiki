## Payload

```js
{
  permission_type: number,  // 1=meeting, 2=committee, 3=organization
  permission_id: number,    // Id of object, organization's id is the 1
  search: [
      {
         "username": string,
         "email": string
      }
  ]
 }
```
## Returns

```js
{
  username/email: string [   // concatenated username and email from search
      {
          "id": number,
          "first_name": string,
          "last_name": string,
          "email": string,
      }
  ]
}
```
A dictionary with a concatenated string of username and email from search as key and a result-list of objects with user_id, first-, last-name and email.

## Logic

This presenter can be used to search for users with a list of search-objects with complete username and email. The result include all users, where either the correct username or the complete email-address matches on a per search-object basis. 

## Permissions

The necessary permission is part of the payload and send in the permission fields. You should define it in context of your search, i.e. do you want to add a user to a meeting use the scope of that meeting, do you look for a committee-manager, you should give him a committee-scope.
The permission scope consists of a permission_type from enum UserScope, where 1 is the meeting, 2 the committee and 3 the organization. The second part is the permission_id of the object, for instance permission_type=1, permission_id=5 means permission for meeting/5.
