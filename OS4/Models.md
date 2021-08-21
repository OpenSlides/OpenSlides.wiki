All models are defined in the [models.yml](https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/models.yml). Models are grouped in collections. A specific model consists of fields, which can hold arbitrary values.

## null values

Saving `null`/`undefined` (Javascript), `None` (Python), ... into a field deleted the field, so there is no difference between the absence of a field and a null value.

## Model fields
- `collection`: E.g. `motion`. Holds all objects from the same type. Valid names must fully match `^([a-z]+|[a-z][a-z_]*[a-z])$`
- `id`: Each model of a collection has a unique id. Valid ids must fully match `[1-9][0-9]*`
- `field`: A model has fields. Valid fields must fully match `^[a-z][a-z0-9_]*\$?[a-z0-9_]*$`
- `fqid` (full-qualified id): Identifies a specific model: `<collection>/<id>`
- `fqfield`: (full-qualified field): Identifies a specific field of a specific model: `<collection>/<id>/<field>`
- `collectionfield`: Identifies a "generic" field of a collection: `<collection>/<field>`

## Template fields

Template fields are fields where the field name itself is not fixed but structured:

- A _template field_ is a field which name includes exactly one dollar sign (`$`). It must be followed by an underscore (`_`) or `$` is at the end of the field name. Otherwise the field name is invalid (also multiple `$`) or not a template field. The value of a template field holds _replacements_, a list of non-empty strings. A replacement must not start with an underscore.
- The `$` splits a template field name into a prefix and suffix. The `$` is not included in neither of both. The prefix of a template field name must be unique within all collection fields.
- _structured fields_ are from template fields derived fields, where one replacement is inserted behind the `$`.

### Examples

- ```
  group_$_ids = ["2", "4"]
  group_$2_ids = [6]
  group_$4_ids = []
  ```
- ```
  group_$_ids = []
  ```
- ```
  group_$ = ["2", "4"]
  group_$2 = [6]
  group_$4 = []
  ```
- ```
  group_$ = []
  ```
- ```
  logo_$_id = ["web_header"]
  logo_$web_header_id = [3]
  ```
- Invalid:
  ```
  group_$_user_$_ids = ["4"]
  ```
- Invalid:
  ```
  group_$ = ["_2"]
  group_$_2 = [6]
  ```
- Invalid:
  ```
  group_$ids = ["2"]
  group_$2ids = [6]
  ```

### Conclusions

- If a field is a template or structured field can be determinated by checking, if the field name contains a `$`.
- Since the prefixes are unique, it can be determinated by the prefix which template field it is.
- To distinguish between template fields and structured fields, one can:
    * check the length of the field name, or
    * check, if the field name contains `$_` or have `$` at the end.
- This substring extract the replacement from a structured field: `[len(prefix)+1:len(structuredField)-len(suffix)]`. Note that if this is a much needed operation, the length of prefix and suffix can be preprocessed.

## Models ordered in trees
Some collections have a tree-ordering. The order is determined by two fields `parent_id` and `weight`. These fields might have different collection-specific names, but for this generic explanation we will keep these names.

Root elements have `parent_id=0` and each model sharing the same `parent_id` are children of this parent. The weight orders the children of a parent with higher weights being lower/later. We have special requirements for `weight`: The weights are chosen as one would traverse the tree in preorder, having only even weights (0, 2, 4, 6, ...). Additionally, every tree-ordered models have a calculated field `level` representing the depth of each item.

Example (parenthesis: (weight, level)):
```
A (0, 0)
  -A1 (2, 1)
  -A2 (4, 1)
    -A2.1 (6, 2)
  -A3 (8, 1)
B (10, 0)
  -B1 (12, 1)
```

The advantage is the displaying in the client: Sorting all items by `weight` and displaying a flat list with each indentations linear to `level` results in the tree for the user. Some notes for the `weight` field:

- sort action (actions which reorder the tree with a new order provided by the client) currently can only sort the whole tree (see [the tree sort mixin](https://github.com/OpenSlides/openslides-backend/blob/master/openslides_backend/action/mixins/tree_sort_mixin.py))
- adding a new element as a child to a parent can be done by setting the `parent_id` accordingly and setting `weight=parent.weight+1`. This results in these elements being always the first child. This has the advantage, that the last child must not be searched during the creating to get the last child's weight. When adding multiple new elements, they get the same weight. This is ok since the client always additionally sorts by `id`, so the order is still defined. Note: if new elements should come last, one can reverse the weights having the highest item the highest weight and reverse the sorting in the client.

When does this doesn't work:
- Removing one element (E.g. deleting of A2 in the example): The child (A2.1) will be moved to the root, which is ok. But A3 now looks like being a child of A2 instead of A (the `parent_id` relation is still ok).

How to fix this: The client has to sort the tree, or the backend must recalculate all weights.
