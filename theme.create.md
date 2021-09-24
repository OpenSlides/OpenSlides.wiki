## Payload

```js
{
  // Required
  name: string;
  primary: {
    50: HtmlColor;
    100: HtmlColor;
    200: HtmlColor;
    300: HtmlColor;
    400: HtmlColor;
    500: HtmlColor;
    600: HtmlColor;
    700: HtmlColor;
    800: HtmlColor;
    900: HtmlColor;
    A100: HtmlColor;
    A200: HtmlColor;
    A400: HtmlColor;
    A700: HtmlColor;
  }
  accent: {
    50: HtmlColor;
    100: HtmlColor;
    200: HtmlColor;
    300: HtmlColor;
    400: HtmlColor;
    500: HtmlColor;
    600: HtmlColor;
    700: HtmlColor;
    800: HtmlColor;
    900: HtmlColor;
    A100: HtmlColor;
    A200: HtmlColor;
    A400: HtmlColor;
    A700: HtmlColor;
  }
  warn: {
    50: HtmlColor;
    100: HtmlColor;
    200: HtmlColor;
    300: HtmlColor;
    400: HtmlColor;
    500: HtmlColor;
    600: HtmlColor;
    700: HtmlColor;
    800: HtmlColor;
    900: HtmlColor;
    A100: HtmlColor;
    A200: HtmlColor;
    A400: HtmlColor;
    A700: HtmlColor;
  }
}
```

## Action

This action creates a new theme with the three given color-palettes under the given name. It returns the `id` of the new created theme.

## Permission

A user needs at least `OML.can_manage_organization`.