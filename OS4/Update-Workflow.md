## Creating updates

Each of the OpenSlides repository has two branches `main` and `stable`.
Aditionally `staging` branches are created temporarilly while changes are being
tested for a new stable update. All development PRs go against the `main`
branches. The `stable` and `staging` branches are unavailable for normal PRs
and should only be pushed by maintainers using the helper script
`dev/scripts/make-update.sh` which accumulates changes into updates. There are
`make` targets encapsulating this script for easier access

- `services-to-main` : `dev/scripts/make-update.sh fetch-all-changes`
- `staging-update` : `dev/scripts/make-update.sh staging`
- `stable-update` : `dev/scripts/make-update.sh stable`


The process of creating a new stable update involves three major steps:

1. Creating an initial staging update.

   This involves:
   - Forwarding services along their main branches to a chosen point in time
   which then is fixated and the first staging update will be based on. \
   Importantly the commits should be chosen such that all changes that may have
   been included in a previous update by being cherry-picked onto a `staging`
   branch are included. Otherwise they must be cherry-picked yet again in order
   to not get lost in the new update.
   - Afterwards `staging` branches are created at the chosen commits.

   To accomplish this these steps should be followed:
   - call `make staging-update` and answer `y` when being
   asked to `Update services and create a new commit on main branch now?`
   - **!!!** Merge the resulting commit into `main` by **manually** creating a PR on github.
   - call `make staging-update` again, this time answering `n`

   `staging` branches are created and - after confirmation - pushed directly
   into github.

2. Iteratively integrate fixes or small changes 
   
   PRs that get merged into main can now be cherry-picked onto the newly
   created `staging` branches by adding the 'staging' label to the PR. \
   A github action will notice this and automatically create a new PR to merge
   the changes into the `staging` branch.

   When enough changes have accumulated they can be built into a new staging
   update by yet again calling `make staging-update`. \
   This time the script will notice the presence of the `staging` branches and
   offer to fetch all new changes that have been made on them. \
   These are then committed and pushed into github.

   This step may be repeated so long as new changes get merged into a `staging`
   branch.

3. Combining staging updates into a stable update

   Calling `make stable-update` will fetch the staging branches and create
   appropriate merge commits bringing the changes onto the `stable` branches of
   all repositories. After confirmation these are pushed directly into github. \
   Finally some housekeeping tasks can be executed creating and pushing tags
   created as well as deleting the `staging` branches.


Every staging update will increment the patch number (i.e. The 3rd in the
version string) with respect to the latest stable version. \
If the minor version (i.e. The 2nd in the version string) is to be increased
this can be achieved by overriding the version number accordingly when being
asked `to confirm the staging version to be used`.


## Hotfixes

> At the moment the hotfix workflow is not supported. However a concept is
> thought of and should be implemented in the near future. \
> The following instructions are deprecated.

Sometimes a stable version contains a problem which must be fixed quickly and
cannot wait until the next staging cycle has completed.

In such cases the developer must create a PR that goes against the `stable`
branch of the affected service. After merging `make hotfix-update` will pick it
up and create a new stable release that only contains this change (while the
`main` branches may already contain other changes).

In order to also reflect this change in the `main` branch, a PR merging `stable
-> main` should be opened.


## Building images

Images can be built from the checked out repository using `dev/docker/build.sh`.
They will be automatically tagged depending on the current branch.

- `stable` -> `4.x.x`
- `main` -> `4.x.x-staging-YYYYMMDD-<commit_sha>`

The tag is also injected into `openslides-client/client/src/assets/version.txt`
in order for the client to be able to reflect the version (on the /info page).

Builds are also automatically triggered via github action for new commits on
either the `staging` or `stable` branch in the main repository (see
`.github/workflows/build-images.yml`).
