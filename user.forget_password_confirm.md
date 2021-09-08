## Header

```js
{
  authorization: String;
}
```

## Payload

```js
{
  // Required fields
  new_password: String;
}
```

## Action

This action confirms the changing of a user's password without being authenticated. After a user entered their email-address and clicked on the by an email received link, the user has to enter a new password.
This new password will be sent by this action to the backend. Besides, the client has to send a token as `authorization` header. The token is read from a query-parameter given by the url. 