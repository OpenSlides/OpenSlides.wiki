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
    theme: Id;
    
// Group B
    enable_electronic_voting: boolean;
    reset_password_verbose_errors: boolean;
    limit_of_meetings: int;

}
```

## Action
Updates the organization.

The property `theme` of an organization is a dictionary with the following keys: `value` and `colors`. `value` is a string, required and the name of the theme. `colors` is an optional dictionary, that contains keys to describe specific color-values for the theme.
If the key `colors` is given, then the keys `primary-500`, `accent-500` and `warn-500` are required. With these keys the client can create a whole color-palette to have 14 different color-values per theme-palette (a theme-palette is either `primary`, `warn` or `accent`).
Other keys are optional.
42 of 44 keys have the format:
`(primary | accent | warn)-(50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 | A100 | A200 | A400 | A700)`

The two other keys are: `is_dark_theme` and `background_color`.

## Permissions
- Users with OML of `can_manage_organization` can modify group A
- Users with OML of `superadmin` can modify group B
