All models are defined in the [models.yml](https://github.com/OpenSlides/OpenSlides/blob/openslides4-dev/docs/models.yml). Models are grouped in collections. A specific model consists of fields, which can hold arbitrary values.

## null values

Saving `null`/`undefined` (Javascript), `None` (Python), ... into a field deleted the field, so there is no difference between the absence of a field and a null value.

## Model fields
- `collection`: E.g. `motion`. Holds all objects from the same type. Valid names must fully match `[a-z]+ | [a-z][a-z_]*[a-z]`
- `id`: Each model of a collection has a unique id. Valid ids must fully match `[1-9][0-9]*`
- `field`: A model has fields. Valid fields must fully match `[a-z][a-z0-9_]*$?[a-z0-9_]*`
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
- This substring extract the replacement from a structured field: `([len(prefix):len(structuredField)-len(suffix)])`. Note that if this is a much needed operation, the length of prefix and suffix can be preprocessed.
