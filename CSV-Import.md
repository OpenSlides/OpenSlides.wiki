# CSV Import

OpenSlides supports CSV imports for agenda, motions and participants. The following **example files** should help to use the correct CSV format. Read the hints of the corresponding csv import page in OpenSlides.

## Agenda
_supported since OpenSlides 1.6_

Required values: `title, [text], [duration]`

* English: [agenda-demo_en.csv](https://raw.githubusercontent.com/OpenSlides/OpenSlides/stable/1.7.x/extras/csv-examples/agenda-demo_en.csv)
* German: [agenda-demo_de.csv](https://raw.githubusercontent.com/OpenSlides/OpenSlides/stable/1.7.x/extras/csv-examples/agenda-demo_de.csv)

**For OpenSlides 2.0:**
* English: [agenda-demo_en.csv](https://raw.github.com/OpenSlides/OpenSlides/master/extras/csv-examples/agenda-demo_en.csv)
* German: [agenda-demo_de.csv](https://raw.github.com/OpenSlides/OpenSlides/master/extras/csv-examples/agenda-demo_de.csv)


## Motions
_supported since OpenSlides 1.4_

Required values: `[identifier], title, text, [reason], [submitter], [category]`

* English: [motions-demo_en.csv](https://raw.github.com/OpenSlides/OpenSlides/master/extras/csv-examples/motions-demo_en.csv)
* German: [motions-demo_de.csv](https://raw.github.com/OpenSlides/OpenSlides/master/extras/csv-examples/motions-demo_de.csv)

## Participants
_supported since OpenSlides 1.4_

Required values: `[title], first name, last name, [gender], [email], [group id], [structure level], [committee], [about me], [comment], [is active]`

Default groups: Delegate (`3`), Staff (`4`)

* English: [participants-demo_en.csv](https://raw.githubusercontent.com/OpenSlides/OpenSlides/stable/1.7.x/extras/csv-examples/participants-demo_en.csv)
* German: [participants-demo_de.csv](https://raw.githubusercontent.com/OpenSlides/OpenSlides/stable/1.7.x/extras/csv-examples/participants-demo_de.csv)

**For OpenSlides 2.0:**

Required values: `[title], first_name, last_name, [structure_level], [groups], [comment], [is_active]`

* English: [participants-demo_en.csv](https://raw.githubusercontent.com/OpenSlides/OpenSlides/master/extras/csv-examples/participants-demo_en.csv)
* German: [participants-demo_de.csv](https://raw.githubusercontent.com/OpenSlides/OpenSlides/master/extras/csv-examples/participants-demo_de.csv)

***

## Archive (for old OpenSlides versions)
### Motions
_OpenSlides 1.3 only_

Required values: `[number], title, text, [reason], first_name, last_name, [is_group]`

* English: [motions-demo_en.csv](https://raw.github.com/OpenSlides/OpenSlides/stable/1.3.x/extras/csv-examples/motions-demo_en.csv)
* German: [motions-demo_de.csv](https://raw.github.com/OpenSlides/OpenSlides/stable/1.3.x/extras/csv-examples/motions-demo_de.csv)

### Participants
_OpenSlides 1.3 only_

Required values: `first_name, last_name, gender, group, type, committee, comment`

* English: [participants-demo_en.csv](https://raw.github.com/OpenSlides/OpenSlides/stable/1.3.x/extras/csv-examples/participants-demo_en.csv)
* German: [participants-demo_de.csv](https://raw.github.com/OpenSlides/OpenSlides/stable/1.3.x/extras/csv-examples/participants-demo_de.csv)