## Introduction

The central point of administering the logical data models of the openslides database is the file models.yml in the openslides-repository, directory docs. But that isn't sufficient, there are some more steps to go. Here you'll find the steps to go for the example of the field `dont_set_identifier`. During the work on https://github.com/OpenSlides/openslides-backend/issues/939 there was the need to add this field
to the collection motion_state. 

## Steps to do
1. Add the field to the models.yml in repository `openslides`, directory docs, see HERE.
2. Complement it in the Documentation, where needed. In this case it is needed in the actions [motion_state.create](https://github.com/OpenSlides/OpenSlides/wiki/motion_state.create) and [motion_state.update](https://github.com/OpenSlides/OpenSlides/wiki/motion_state.update) 