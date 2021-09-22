# Work in progress
## Introduction

The central point of administering the logical data models of the openslides database is the file models.yml in the openslides-repository, directory docs. But that isn't sufficient, there are some more steps to go. Here you'll find the steps to go for the example of the field `dont_set_identifier`. During the work on https://github.com/OpenSlides/openslides-backend/issues/939 there was the need to add this field
to the collection motion_state. 

## Steps to do
1. Add the field to the models.yml in repository `openslides`, directory docs, see HERE.
1. Complement it in the Documentation, where needed. In this case it is needed in the actions [motion_state.create](https://github.com/OpenSlides/OpenSlides/wiki/motion_state.create) and [motion_state.update](https://github.com/OpenSlides/OpenSlides/wiki/motion_state.update)
1. Edit [initial-data.json](https://github.com/OpenSlides/OpenSlides/blob/master/docker/initial-data.json) and add the field to the initial-data, if needed.
1. Edit [example-data.json](https://github.com/OpenSlides/OpenSlides/blob/master/docs/example-data.json) and add the field if needed.
1. Backend: Generate models.py in backend
1. Backend: Write migration code in backend. This is needed, if you want to fill some initial data into existing databases. It is necessary, if the new field is required or has a default value. The field `dont_set_identifier` has a default value. A comparable migration is [here](https://github.com/OpenSlides/openslides-backend/blob/master/migrations/migrations/0001_limit_of_meetings.py) . TODO: Substitute this by original code, when it is in repositiory! A link to more complex migration code you'll find [here](https://github.com/OpenSlides/openslides-backend/blob/master/migrations/migrations/0002_archive_meetings.py).
1. New target initial.json
1. hash in workflow
1. test migration
1. ...