**Draft version**

## Payload

```
// required
data: {
        title: string,
        first_name: string,
        last_name: string,
        email: string,
        pronoun: string,
        gender: string,
        username: string,
        default_password: string,
        is_active: boolean,
        is_physical_person: boolean,
        structure_level: string,
        number: string,
        vote_weight: Decimal,
        // optional
        saml_id: string,
      }[],
```

## Action



### User matching
Matching username, saml_id, [first_name, last_name, email must all match]. On match warning, else create

## Permission
permissions analogue to the user.create and user.update actions. In case of user update, remove fields from payload, that don't change the content compared to database for avoiding unnecessary permission errors. Don't forget the special permissions for default_passwort on user.update.