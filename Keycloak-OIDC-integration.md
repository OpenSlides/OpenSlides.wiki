# OpenSlides Keycloak/OIDC Integration

## Abstract

The afford of the OIDC integration is to support the integration of OpenSlides into other systems more easily.

Keycloak is used as the default OIDC provider. Keycloak is deeply integrated into OpenSlides using the keycloak admin API. to provide a seamless user experience.

This issue gives an overview of the planned implementation and the current progress.

## Implementation Details

The OIDC integration is mainly done in openslides-client. Using angular-oauth2-oidc, the client is able to authenticate against the keycloak server.
Authorization code flow with PKCE is used to authenticate the user.
The frontend then uses the access token to authenticate against OpenSlides Services.

The OpenSlides Services use OIDC discovery the get signing keys and validate the access token in a decentralized manner.
Authorization matters (meeting participations etc.) are not handled by the access token by are saved in the datastore.

To ensure a clean logout, keycloak sends a back-channel logout request to openslides-backend. The invalid session id in published using redis.

![Diagram](https://www.plantuml.com/plantuml/png/TLJRRjim37ttLn1zYh0LMx9kQmjaG9hs8UikGRFBIu51asc7Y2jvafmk-_gHlYIEjpxPbdZ8Gvv3XmtPKdlz00LPZBiImVcuTacYJNGUlWRqe0DK_4muC9AXKji89vzBjAk2KWmd4X1AFRXVNCzXaIxhMqUfERvUeT-IQS4_jTcWJOyZFc88EaUugfeWZoc599bE6r8VN4uMfjCa4Mvm-aueNC9eh61XAPAE6A2Ge8Glv5v8SC14mQpY5ZtzqP6SXJlyLM68C7gak8RbxVm6Z4iHp5eN1TeSLI9GII6bECKh1Kll7ie86Sz8SpQqJBnEjwVJbZjJ3T_IkwrC2mmt8k6w2Fky3VNNGsPpeJ4IHYePTF56mSrlPiZq_WTwrlInHKyPeR-tGdHcUE01lZWUzdDON3Tl0n9l5GyaLjw6f-8x9grgZ3bNiEAt8m2mEhwTR7HmrGJ3RBb8Mc2lcmi5jL-kAHZ7f7UNGi8JRX74Q5pRE9jHNlccIStmzzzlmxqTyMC5WN9BDeSDxhXgZTJ5GRS3rV7BOIck54fd0qzQClAaU_nwG3RMDnddxhZD5LVMF2_imrehJbIRF8N6Mzv5D15JENQLDrZxkKbqXvd7i8OHPU2oJFRnXsugCLDUpDppNc2gnFJ7PXYp8O-Jx3rT1HbBTrm7gO7YuxE3v1OVdvITcVBIkIfA7tM8RD-0oNbhT-hle62sf66rd0rNQNpH0Uh8d6SZqIw3MzoPmkbDyXyL9woYEEfKDi1YqH6xEnYkKoCqFnesoiAo9oYjIGMcBpvYaxREL7tzwd-Dr67HFxaeedS6lfBaj4_LPUByF9LIvxspGnX_gAHEEkY3XPjPwofha5UeGIrwg7zDDM6rvWLgMvKTuiMyS6nVtX3BxkA30AFIquFsLEpaz-IgikLQpq8bVm40)

## Progress

A POC was created that covers most of the integration but some parts are missing

- cleanup of the POC (done in PR process)
- example integration with customer IdP (e.g. LDAP, SAML, Okta, etc.)
  - show mapping of user attributes
  - use-case: username generation (from firstname/lastname) for SAML users
  - [SAML mapping issue](https://github.com/OpenSlides/openslides-backend/issues/2674)
    - Support for advanced user provisioning like described [here](https://github.com/OpenSlides/openslides-backend/issues/2674) 
- Seamless user management [Issue #6822](https://github.com/OpenSlides/OpenSlides/issues/6822))
- User data synchronization (details and progress here:  [Issue #6814](https://github.com/OpenSlides/OpenSlides/issues/6814))
- keycloak email template customization [Issue #6824](https://github.com/OpenSlides/OpenSlides/issues/6824))
- backend service startup fails if keycloak is not configured yet (first boot-up before keycloak-init was executed)
  - problem here is that OIDC discovery is done when backend starts
  - OIDC discovery should be done when the first token is validated
- Migration of custom token validation/processing to standard solutions (for python: authlib integration, and coreos/go-oidc for go services)
- Keycloak theming: The current approach re-uses the frontend web application for rendering the login form. The solution should be discussed and cleaned up
