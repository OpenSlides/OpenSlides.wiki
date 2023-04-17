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
Updates a user from SSO-Provider with the unique key `saml_id` instead of the user's `id`.
The action must be `STACK_INTERNAL`. It should be called only from auth service. 

## Permissions
This action can be called only from inside the stack. This will be done from the auth service on login of a new user for OpenSlides. There are no more permissions required.