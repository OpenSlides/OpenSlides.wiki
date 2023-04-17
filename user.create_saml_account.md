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
Creates a user only for Single Sign On with a unique `saml_id`. The `saml_id` must not exist yet
As the field `username` is required, we copy the `saml_id` from payload to the `username` field. It is guaranteed to be unique.
The action must be `STACK_INTERNAL`. It should be called only from the auth service. 

Error- Checks:
- 
- There may be no user with equal first_name, last_name and email.

Fields to set other as the given values:

- `password`: do not fill
- `default_password`: do not fill
- `can_change_own_password`: `False`

As you can see there is no password for local login and the user can't change it.

## Permissions
This action can be called only from inside the stack. This will be done from the auth service on login of a new user for OpenSlides. There are no more permissions required.