## Payload
```
{
// Required
    id: Id;
    
// Optional
// Group A
    name: string;
    description: HTMLStrict;
    legal_notice: string;
    privacy_policy: string;
    login_text: string;
    theme_id: Id;
    theme_ids: Id[]
    
// Group B
    enable_electronic_voting: boolean;
    reset_password_verbose_errors: boolean;
    limit_of_meetings: int;

}
```

## Action
Updates the organization.
It has to be checked that the theme_id has to be one of the theme_ids and cannot be removed from theme_ids.

## Permissions
- Users with OML of `can_manage_organization` can modify group A
- Users with OML of `superadmin` can modify group B
