TODO:
- Note about inclusion into openslides-backend together with the presenter service
- Scope of the service: modifying data.
- How does sorting work
    - lists
    - trees


## Sending emails
Available environment variables:

- `EMAIL_HOST`
- `EMAIL_PORT`
- `EMAIL_HOST_USER`
- `EMAIL_HOST_PASSWORD`
- `EMAIL_USE_SSL`
- `EMAIL_USE_TLS`
- `EMAIL_TIMEOUT`
- `DEFAULT_FROM_EMAIL`

Error handling in OS3:
- https://github.com/OpenSlides/OpenSlides/blob/7315626e18c0515b6ff61551c705156cbd5056cb/server/openslides/users/models.py#L236
- https://github.com/OpenSlides/OpenSlides/blob/master/server/openslides/users/views.py#L520

The action [[user.send_invitation_email]] is mostly called as a bulk action. Please make sure, that exactly one connection to the email host is opened per request to the action service. All actions that access the email host must share the connection.

## Naming conventions:

- Payload: Everything that is sent from the client.
- PayloadElement: A single Element of this list which contains the name of the action and the ActionData.
- ActionData: The list of data that is supplied for a single action.
- Instance (Action data element, ...): May have different names, depending on the context. Most of the time it reflects an instance of a model (e.g. for CUD actions)