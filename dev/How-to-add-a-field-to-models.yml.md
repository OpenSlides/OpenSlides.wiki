## Introduction

The central point of administering the logical data models of the openslides database is the file
[models.yml](https://github.com/OpenSlides/openslides-meta/blob/main/models.yml) in the `openslides-meta` repository. The whole workflow of changing the models.yml and the impact on other services is described [here](https://github.com/OpenSlides/OpenSlides/wiki/Working-with-the-meta-repository#workflow-for-changes-to-the-modelsyml).  

## Steps to do in meta repo
1. Look carefully at the head of the models.yml. There are some rules and hints about it's content.
1. Add the field to the models.yml in repository `openslides-meta`, see [here](https://github.com/OpenSlides/openslides-meta/blob/main/models.yml).
1. Send a pull request to the meta repo.
1. The pull request will sent notifications to some registered users, because the autoupdate-service needs some actions, too, see [here](https://github.com/OpenSlides/openslides-autoupdate-service#update-modelsyml)  

## steps to do in backend repo
1. Complement it in the [Documentation](https://github.com/OpenSlides/OpenSlides/wiki), especially in related action descriptions.
1. Write migration code in the backend. This is needed, if you want to fill some initial data into existing databases. It is necessary, if the new field is required or has a default value. [Here](https://github.com/OpenSlides/openslides-backend/blob/main/migrations/migrations/0003_motion_state_dont_set_identifier.py) you will find a simple migration file. A link to more complex migration code you'll find [here](https://github.com/OpenSlides/openslides-backend/blob/main/migrations/migrations/0002_archive_meetings.py).
1. For complex migration code you should write tests, for example see [here](https://github.com/OpenSlides/openslides-backend/blob/main/migrations/tests/test_0002_archive_meetings.py).
1. Edit [initial-data.json](https://github.com/OpenSlides/openslides-backend/blob/main/global/data/initial-data.json) and add the field to the initial-data, if needed. Set the `_migration_index` to the `target_migration_index` of your migration-file.
1. Edit [example-data.json](https://github.com/OpenSlides/openslides-backend/blob/main/global/data/example-data.json) and add the field if needed.
1. To create the necessary models.py, you need the environment. With some python experience you could build a virtualenv using the dev/requirements-development.txt. The easiest way is the docker-way: `make run-dev` build a working docker setup. There you'll have a terminal for further commands:
    * Call `make generate-models` to generate the models.py
    * Call `make check-all` checks, if models.yml, models.py, initial-data.json and example-data.json are valid and up-to-date
    * Call `make test` calls all the backend-tests.
1. Send a pull request to the backend repo. Github uses the same tests as above and all of them are required to pass.
