## Payload

```js
{
  permission_scope: [
      {"enum": [1, 2, 3]},  # Permission scopes Meeting, Committee, Organization
      {"type": "number"},   # Id of object, 1 for organization
  ],
  search: [
      "type": "array",
      "minItems": 1,
      "items": [
          "type": "array",
          "minItems": 2,
          "maxItems": 2,
          {"type": "string"},  # username
          {"type": "string"},  # email-adress
      ],
  ]
 }
```
Example payload from test_search_users_by_name_email.py:
```
status_code, data = self.request(
            "search_users_by_name_email",
            {
                "permission_scope": [1, 1],   
                "search": [
                    ["user2", ""],
                    ["", "userX@test.de"],
                    ["user2", "userX@test.de"],
                ],
            },
        )
```

## Returns

```js
{
  username/email: [(id, first_name, last_name, email)]
}
```
A dictionary with a concatenated string of username and email from search as key and a result-list of tuples with user_id, first-, last-name and email.

## Logic

This presenter can be used to search for users with a list of tuples from complete username and email. The result include all users, where either the correct username or the complete email-address matches on a per (username, email)-tuple basis. 

## Permissions

The necessary permission is part of the payload and send in the permission_scope. You should define it in context of your search, i.e. do you want to add a user to a meting use the scope of that meeting, do you look for a committee-manager, you should give him a committee-scope.
The permission_scope consists of a number from enum UserScope, where 1 is the meeting, 2 the committee and 3 the organization. The second number is the id of the object, i.e. meeting with id=5 would be (1, 5).
