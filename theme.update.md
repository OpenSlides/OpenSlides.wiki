## Payload


```js
{
  // Required
  id: Id;

  // Optional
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

This action changes the values of a theme given by the `id`.

## Permission

A user needs at least `OML.can_manage_organization`.