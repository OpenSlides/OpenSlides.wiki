## Special uploads and imports
The origin of these imports are some client side csv-uploads with data preview and following import. To use the features and technical abilities of our backend service actions we detached the server parts.
The client will prepare the csv-data as an payload to do the `json-upload`-action. The response of the upload will be the prepared data for the preview, which will be shown by the client. After viewing the data the user can start the `import`-action directly on the backend.

## General format of the result send to the client for preview

```
{
    success: boolean,
    message: string,
    results: {
        id: number,            # number of action_worker to import
        headers: {
            property: string,  # field name/column title
            type: "boolean"|"number"|"string"|"date" in format yyyy-mm-dd|"object"
            is_list: boolean, optional, if not given defaults to `false`
        }[],
        rows: {
            status: string,    # one of ["new", "error", "done", "warning"], could be expanded
            error: string[],   
            data: {            # must be of the given type in `headers` for the column or `null`
                property: value,   # in case of type not `object`
                property: {        # in case of type is `object`
                    value: boolean|number|string|date,
                    info: string,      # one of ["done", "new", "error", "warning"], could be expanded
                    type: "boolean"|"number"|"string"|"date"
            }[],
        }[],
        statistics: {
            text: number,     # text like "Total Number of Items","Created", "Updated", depending the action
        }[],
    }[]  
}  
```

## Example of one result element:
```
{
    headers: [{
        property: "name",
        type: "boolean",
    }, {
        property: "admin",
        type: "object",
        is_list: true,
    }],
    rows: [{
        status: "new",
        error: [],
        data: {
            name: "test",
            admin: {
                value: "fritz",
                info: "done",
                type: "string"
            }
        }
    }]
    statistics: {
        "itemCount": 8,
        "bla": 3,
        "blub": 5
    }
}  
```

## The `info/state` tokens

For notifying the client about the result or state of the whole preview, row or column we use some tokens with following `signification` 

- error: There is an error at this item, which could prevent the import. This depends the individual case!  
- warning: Problem found, but the user may import if he accepts the warning
- new: The referenced object of row/column will be created
- done: The referenced object will be treated as updated, added, found, existent depending the context
- generated: Can be used for fields like default_password or username, if they are generated
