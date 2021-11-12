## Payload
```
{
// Required
    data: object;
}
```

## Action
Initialize the database with a set of data, defaulting in initial_data.json, when `data` is empty.
The data is the only field in the payload.

* The database must be empty
* The data has to be validated

## Permissions
This action is an internal action and should technically only be reachable from inside the docker network.
There are no permissions required.