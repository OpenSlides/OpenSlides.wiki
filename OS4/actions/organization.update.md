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
    theme: {
        value: string,
        colors?: {
            /* Required */
            primary-500: HTMLColor;
            accent-500: HTMLColor;
            warn-500: HTMLColor;

            /* Optional */
            background_color?: HTMLColor;
            is_dark_theme?: boolean;
            primary-50?: HTMLColor;
            primary-100?: HTMLColor;
            primary-200?: HTMLColor;
            primary-300?: HTMLColor;
            primary-400?: HTMLColor;
            primary-600?: HTMLColor;
            primary-700?: HTMLColor;
            primary-800?: HTMLColor;
            primary-900?: HTMLColor;
            primary-A100?: HTMLColor;
            primary-A200?: HTMLColor;
            primary-A400?: HTMLColor;
            primary-A700?: HTMLColor;
            accent-50?: HTMLColor;
            accent-100?: HTMLColor;
            accent-200?: HTMLColor;
            accent-300?: HTMLColor;
            accent-400?: HTMLColor;
            accent-600?: HTMLColor;
            accent-700?: HTMLColor;
            accent-800?: HTMLColor;
            accent-900?: HTMLColor;
            accent-A100?: HTMLColor;
            accent-A200?: HTMLColor;
            accent-A400?: HTMLColor;
            accent-A700?: HTMLColor;
            warn-50?: HTMLColor;
            warn-100?: HTMLColor;
            warn-200?: HTMLColor;
            warn-300?: HTMLColor;
            warn-400?: HTMLColor;
            warn-600?: HTMLColor;
            warn-700?: HTMLColor;
            warn-800?: HTMLColor;
            warn-900?: HTMLColor;
            warn-A100?: HTMLColor;
            warn-A200?: HTMLColor;
            warn-A400?: HTMLColor;
            warn-A700?: HTMLColor;
        }
    };
    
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
