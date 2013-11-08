# CSV Import

OpenSlides supports CSV imports for motions and participants. The following example files should help to use the correct CSV format.

## Import motions

### OpenSlides 1.5.x / 1.4.x
* Required comma separated values: `identifier, title, text, reason, submitter (clean name), category`
* Identifier, reason, submitter and category are optional and may be empty.
* The first line (header) is ignored.
* Required CSV file encoding is UTF-8.
* Example CSV file:
 * [motions-demo_en.csv](https://raw.github.com/OpenSlides/OpenSlides/master/extras/csv-examples/motions-demo_en.csv) (English)
 * [motions-demo_de.csv](https://raw.github.com/OpenSlides/OpenSlides/master/extras/csv-examples/motions-demo_de.csv) (German)

### OpenSlides 1.3.x
* Required comma separated values (number, reason and is_group are optional – they must be present but may be empty):
`number, title, text, reason, first_name, last_name, is_group`
Note: _is_group_ will only work on OpenSlides v1.3.x and newer
* The first line (header) is ignored.
* Required CSV file encoding is UTF-8.
* Example CSV file (works with OpenSlides 1.3.x):
 * [motions-demo_en.csv](https://raw.github.com/OpenSlides/OpenSlides/stable/1.3.x/extras/csv-examples/motions-demo_en.csv) (English)
 * [motions-demo_de.csv](https://raw.github.com/OpenSlides/OpenSlides/stable/1.3.x/extras/csv-examples/motions-demo_de.csv) (German)

## Import participants

### OpenSlides 1.5.x / 1.4.x
* Required comma separated values: `title, first name, last name, gender, email, group id, structure level, committee, about me, comment, is active`
* Default groups: Delegate (`3`), Staff (`4`)
* At least first name or last name have to filled in. All other fields are optional and may be empty.
* The first line (header) is ignored.
* Required CSV file encoding is UTF-8.
* Example CSV file:
 * [participants-demo_en.csv](https://raw.github.com/OpenSlides/OpenSlides/master/extras/csv-examples/participants-demo_en.csv) (English)
 * [participants-demo_de.csv](https://raw.github.com/OpenSlides/OpenSlides/master/extras/csv-examples/participants-demo_de.csv) (German)

### OpenSlides 1.3.x
* Required comma separated values:
`first_name, last_name, gender, group, type, committee, comment`
* The first line (header) is ignored.
* Required CSV file encoding is UTF-8.
* Example CSV file (works with OpenSlides 1.3.x):
 * [participants-demo_en.csv](https://raw.github.com/OpenSlides/OpenSlides/stable/1.3.x/extras/csv-examples/participants-demo_en.csv) (English)
 * [participants-demo_de.csv](https://raw.github.com/OpenSlides/OpenSlides/stable/1.3.x/extras/csv-examples/participants-demo_de.csv) (German)