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
    theme: string;
    custom_translations: JSON;

// Group B
    enable_electronic_voting: boolean;
    reset_password_verbose_errors: boolean;

}
```

## Action
Updates the organisation.

## Permissions
- Users with OML of `can_manage_organisation` can modify group A
- Users with OML of `superadmin` can modify group B
