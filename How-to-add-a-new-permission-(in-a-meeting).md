1. See the [permission.yml](https://raw.githubusercontent.com/OpenSlides/OpenSlides/master/docs/permission.yml) (under /<project-root>/docs/permission.yml)
2. Add a new permission by writing the permission into the permission-tree
3. Create a PR in the main-repo (OpenSlides/OpenSlides)
4. Then, generate a new `permissions.yml` by calling 

    a. (in openslides-backend) `make run-dev`

    b. `make generate-permissions`

    c. The permission is now available and can be used.
