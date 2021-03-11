TODO:
- Note about inclusion into openslides-backend together with the presenter service
- Scope of the service: modifying data.
- How does sorting work
    - lists
    - trees

Naming conventions:

- Payload: Everything that is sent from the client.
- PayloadElement: A single Element of this list which contains the name of the action and the ActionData.
- ActionData: The list of data that is supplied for a single action.
- Instance (Action data element, ...): May have different names, depending on the context. Most of the time it reflects an instance of a model (e.g. for CUD actions)