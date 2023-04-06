## Payload
```
{
    saml_id: string;  # required
    title: string;
    first_name: string;
    last_name: string;
    email: string;
    gender: string;
    pronoun: string;
    is_active: boolean;
    is_physical_person: boolean;

}
```

## Action
Creates a user only for SingleSignOn with a unique `saml_id`.
As the field `username` is required, we copy the `saml_id` from payload to the `username`-field. It is guaranteed to be unique!
The action must be created with ActionType.STACK_INTERNAL. It should be called only from auth-service. 

Error- Checks:
- The saml_id from Payload may not exist in user collection
- There may be no user with equal first_name, last_name and email.

Fields to set other as the given values:

- single_sign_on_only: True
- password: not to fill
- default_password: not to fill
- can_change_own_password: false

As you can see there is no password for local login and the user can't change it.

## Permissions
This action can be called only from inside the stack. This will be done from the auth-service on login of a new user for openslides. There are no more permissions required.