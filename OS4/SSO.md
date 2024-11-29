# Single Sign On via SAML

OpenSlides offers single sign on via [SAML authentication](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html).
It ca be enabled and configured as a superadmin in the global settings.

The auth-service has to be restarted for changes in config attributes to take
effect.

```
docker-compose restart auth
```

# Settings

## Login button text

Enter a String that appears as label on the login button. Defaults to ```SAML
Login```

## Attribute mapping

The current implementation maps and updates user attributes given as JSON configuration.
The key of each line is the OpenSlides attribute and the value maps to the IdP user attribute.
Every time the user performs a login via SSO the attributes are updated in OpenSlides. For the current options and their specifics see [here](https://github.com/OpenSlides/openslides-backend/blob/main/docs/actions/organization.update.md) and [here](https://github.com/OpenSlides/openslides-backend/blob/main/docs/actions/user.save_saml_account.md).

## Metadata of Identity Provider (IdP)

This metadata file is provided by the IdP.
An example file of what it's form is expected to look like is provided in [our auth-service](https://github.com/OpenSlides/openslides-auth-service/blob/main/auth/src/example_metadata_idp.xml)

## Metadata of Service Provider (SP)

Currently the metadata file of the SP (OpenSlides itself is the SP) has to be created outside of OpenSlides.
An example is available in [our auth-service](https://github.com/OpenSlides/openslides-auth-service/blob/main/auth/src/example_metadata_sp.xml).
All "FILL" strings have to be replaced by a valid config.
For information about how to fill the configuration correctly refer to [the
official documentation](http://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html).

## Private Key

A X509 key to encrypt the communication to the IdP.
The attribute ``` <X509Certificate>``` in the SP metadata has to contain the public key (certificate) to this private key.

The following command can be used to generate a key pair:
```
openssl req -new -x509 -days 3652 -nodes -out sp.crt -keyout sp.key
```