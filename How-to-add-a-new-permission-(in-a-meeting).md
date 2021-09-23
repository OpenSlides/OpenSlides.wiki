1. See the [permission.yml](https://raw.githubusercontent.com/OpenSlides/OpenSlides/master/docs/permission.yml) (under "/< project-root >/docs/permission.yml")
2. Add a new permission by writing the permission into the permission-tree (in the permission.yml). Lower permissions (permissions with indent) are inherited by the higher permissions.
3. Add the new permission to the [models.yml](https://raw.githubusercontent.com/OpenSlides/OpenSlides/master/docs/models.yml) (under "/< project-root >/docs/models.yml")
4. Create a PR in the main-repo (OpenSlides/OpenSlides)
5. Then, generate a new `permissions.py` and a new `models.py` by calling 

    a. (in openslides-backend) `make run-dev`

    b. `make generate-permissions`

    c. `make generate-models`

    c. The permission is now available and can be used.