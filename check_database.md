# Payload
```
{
}
```

# Returns
If okay:
```
{
    ok: boolean,
}
```
else:
```
{
    ok: boolean,
    errors: string,
}
```

# Logic
Go through all non-deleted meeting, export them and use the checker on the result.
Collect all the errors of the meetings.
If errors is empty, returns ok: True and errors: "".
Else returns ok: False and the joined errors.

# Permissions
The user must be OML Superadmin. 