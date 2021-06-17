Every `meeting` has one `agenda`. The agenda of a meeting contains agenda items, which contain `content_object`s. A content object is a relation from an agenda item to a corresponding view model (like `topic`, `motion` or `assignment`).
The agenda items of an agenda are aligned by their keys `weight` and `level`. An agenda item with the lowest `weight` is at the top of the agenda. The `level` indicates, if an agenda item is on the root layer or it has a parent (then the agenda item's key `parent_id` is not equals to `null`).

TODO:
- `agenda_item` and `topic` model
- relation to content objects
- deletion of agenda items vs. deletion of content objects
    - deletion of agenda items with topics as content objects
- auto-creation of agenda items
- creating agenda items manually
- agenda item tree, visibilities, calculated fields

## Additional fields during creation of agenda content objects

During creation of agenda content object additional fields can be given to modify the behavior of the created agenda item:
- `agenda_create: boolean;`
- `agenda_type: number;`
- `agenda_parent_id: number;`
- `agenda_comment: string;`
- `agenda_duration: number;`
- `agenda_weight: number;`

Regarding `agenda_create`: This field indicates, if the agenda item should be created (true), should not be created (false) or use the default (undefined/null). Note: There is a setting (`meeting/agenda_item_creation`) which takes control over this field:

- `always`: force set `agenda_create` to true
- `never`: force set `agenda_create` to false
- `default_yes`: set `agenda_create` to true, if it was undefined/null
- `default_no`: force set `agenda_create` to false, if it was undefined/null

For topics the field `agenda_create` has no effect: An agenda item is always created for topics.

All other fields are used for the created agenda item directly.
