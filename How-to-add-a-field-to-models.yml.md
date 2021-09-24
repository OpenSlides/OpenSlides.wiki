# WIP: **With https://github.com/OpenSlides/OpenSlides/issues/6234 we could push and merge the models.yml in openslides before backend**
## Introduction

Please, check if the steps are enough. Maybe we have to sync other services to, autoupdate and management services for instance. And maybe we will have states in this process, were the whole system doesn't fit together. 

The central point of administering the logical data models of the openslides database is the file models.yml in the openslides-repository, directory docs. But that isn't sufficient, there are some more steps to go. Here you'll find the steps to go for the example of the field `dont_set_identifier`. During the work on https://github.com/OpenSlides/openslides-backend/issues/939 there was the need to add this field
to the collection motion_state.

## Steps to do
1. Add the field to the models.yml in repository `openslides`, directory docs, see HERE.
1. Complement it in the Documentation, where needed. In this case it is needed in the actions [motion_state.create](https://github.com/OpenSlides/OpenSlides/wiki/motion_state.create) and [motion_state.update](https://github.com/OpenSlides/OpenSlides/wiki/motion_state.update)
1. Backend: Generate models.py in backend: **MODELS_PATH=../docs/models.yml make generate-models** in openslides-backend.
1. Backend: Write migration code in backend. This is needed, if you want to fill some initial data into existing databases. It is necessary, if the new field is required or has a default value. The field `dont_set_identifier` has a default value, [Here](https://github.com/OpenSlides/openslides-backend/blob/master/migrations/migrations/0003_motion_state_dont_set_identifier.py) is the migration file. A link to more complex migration code you'll find [here](https://github.com/OpenSlides/openslides-backend/blob/master/migrations/migrations/0002_archive_meetings.py). 
1. Backend: For complex migration code you should write a test, for example see [here](https://github.com/OpenSlides/openslides-backend/blob/master/migrations/tests/test_0002_archive_meetings.py). To run the tests, go to openslides-backend/migrations and call `make run-dev`. In the terminal call `python /usr/local/bin/pytest tests` to run them.
1. Edit [initial-data.json](https://github.com/OpenSlides/OpenSlides/blob/master/docker/initial-data.json) and add the field to the initial-data, if needed. Set the `_migration_index` to the `target_migration_index` of your migration-file. In the case of `dont_set_identifier` this is 4.
1. Edit [example-data.json](https://github.com/OpenSlides/OpenSlides/blob/master/docs/example-data.json) and add the field if needed.
1. Get the hash from initial-data.json with `md5sum docker/initial-data.json` and put it .github/workflow/md5_check_initial-data.yml.
1. Backend: Run the tests and fix the errors. There can be errors, especially in meeting import.
1. Backend: If everything is done, you could push the backend changes and create a pull request. 
1. Manage Service: Update default initial data. Push and merge the changes. 
1. If the PR from backend is merged and it's master is pulled, change the backend-submodule in openslides and create a pull request for it.  

