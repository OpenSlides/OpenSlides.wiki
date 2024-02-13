Multiple services use the [meta repository](https://github.com/OpenSlides/openslides-meta) as a
submodule. This page summarizes a few tips & tricks on working with the meta repo and submodules in
general.

## Workflow for changes to the models.yml

1. Create a PR in the meta repo with the changes.
2. Adjust the service(s) which you are willing to.
3. Wait for all other services to implement the changes.
    - Note: Thanks to the meta repo, this has become as easy as checking out the PR in the
      submodule.
4. Merge the meta PR.
5. Update the submodule in the PRs of the other services and merge them as well. This should be done
   directly after step 4.

## Freshly including the meta repository in another service

`git submodule add --name openslides-meta -- git@github.com:OpenSlides/openslides-meta.git path/in/repo`

Replace `path/in/repo` with the actual path where the meta folder should live. It does not have to
be named `openslides-meta`, most common is simply `meta`. Importantly, for uniformity, the name
should always be `openslides-meta`, regardless of the path.

### Setting up remotes

In a freshly cloned repo (not only the meta repo), the remotes are probably setup wrong. The most common idiom when working with forks is to name your personal remote `origin` and the OpenSlides remote `upstream`. The following script sets up these remotes:

```
user=<your github username>
repo=$(basename `git config --get remote.origin.url`)

git remote set-url origin git@github.com:$user/$repo
git remote add upstream git@github.com:OpenSlides/$repo
```

Other remotes, e.g., from other developers can be added analogous to upstream.

## Config for automatic submodule checkout

Per default, git does not checkout the respective submodule version when switching to another
branch. However, most of the time, this is necessary, since the actual code is tied to, e.g., the
content of the `models.yml`. There are two ways to do that:
- use `git checkout --recurse-submodule <branch>` on every checkout
- set `git config --global submodule.recurse true` once

The latter option means less work and not having to think about it, so it is the recommended way of
doing this.

## Rebasing of old backend branches

If you have backend branches from before the introduction of the meta repo, it is a bit tricky to
merge the new main into them to have them up-to-date. Here is a guideline on how to do this:

```
git checkout <branch-to-update>
git fetch upstream
git merge upstream/main
rm -r global/meta
rm -r global/meta*
# remove all other conflicts, as far as possible
git add .
git submodule add --name openslides-meta --force -- https://github.com/OpenSlides/openslides-meta.git global/meta
git submodule update --init
cd global/meta
git checkout main  # or whichever branch you need
git pull
cd ../..
# remove remaining conflicts if they need the new models yaml
git add .
git merge --continue
```

There may be some caveats which may lead to this not working 100%, so additional commands in between
may be necessary.
