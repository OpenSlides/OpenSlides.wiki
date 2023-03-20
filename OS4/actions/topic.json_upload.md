## Payload
```
{
// required
    data: {"title": string, //required
           //optional
           "text": string,
           "agenda_comment": string,
           "agenda_duration": number,
           "agenda_type": string}[],
    meeting_id: Id, // id of the current meeting.
}
```
## Returns

```
{
    success: boolean,
    message: string,
    results: {
        id: number,            # number of action_worker to import
        headers: {
            property: string,  # field name/column title
            type: "boolean"|"number"|"string"|"object"
        }[],
        rows: {
            status: string,    # one of ["new", "error", "done"], could be expanded
            error: string[],
            data: {
                property: value,   # in case of type not object
                property: {        # in case of type is object
                    value: boolean|number|string,
                    info: string,      # one of ["exists", "new"], could be expanded
                    type: "boolean"|"number"|"string"
            }[],
        }[],
        statistics: {
            text: number,     # text like "Total Number of Items","Created", "Updated", depending the action
        }[],
    }[]  
}  
```

Example of one result element:
```
{
    headers: [{
        property: "name",
        type: "boolean",
    }, {
        property: "admin",
        type: "object"
    }],
    rows: [{
        status: "new",
        error: ["none"],
        data: {
            name: "test",
            admin: {
                value: "fritz",
                info: "exists",
                type: "string"
            }
        }
    }]
    statistics: {
        itemCount: 8,
        bla: 3,
        blub: 5
    }
}  
```



## Action
The data, which is enriched with the meeting_id, is saved in an action_worker. And the action_worker id and the preview data will are returned. For generating the preview data it is looked for errors or duplicates.

## Permission
Need agenda_item.CAN_MANAGE in this meeting