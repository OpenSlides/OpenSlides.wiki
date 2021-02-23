Steps to make an OpenSlides release:

1. Check metadata files:
   * Check `AUTHORS`.
   * Check `CHANGELOG` entries.
   * Check `LICENSE`.
   * Check `README.rst`.
   * Check server requirements (`production.txt` and `big_mode.txt`).
   * Check client requirements (`client/package.json`)

2. Create release commit:
   * Clear working directory and create a new branch.
   * Edit `openslides/__init__.py`: Check and update version number. Remove `-dev`.
   * Edit `CHANGELOG`: Check version number and set release date (stable release only).
   * Edit `client/package.json`: Check version number
   * Create commit: `$ git commit --all --message="Release x.y"`.

3. Create next commit:
   * Edit `openslides/__init__.py`:  Update version number. Add `-dev`.
   * Edit `CHANGELOG`: Write new headline with new version number and release date `(unreleased)` (stable release only).
   * Create commit: `$ git commit --all --message="Update version to x.y-dev"`.

4. Pull request:
   * Push commits to own github repository: `$ git push <repository> <branch>`.
   * Send pull request to OpenSlides/OpenSlides master.
   * Check pull request.
   * Merge pull request.

5. Tag release commit and push it to github. Use an annotated tag and care of the tagger's email address:

        $ git checkout <release_commit_id>  # Normally git checkout HEAD~1 should do it
        $ git tag --annotate x.y --message="OpenSlides x.y"  # Beware of the tagger's email address
        $ git show x.y  # Check tagger and his email address
        $ git push --dry-run git@github.com:OpenSlides/OpenSlides.git x.y # Needs write access to upstream
        $ git push git@github.com:OpenSlides/OpenSlides.git x.y # Needs write access to upstream

6. Mark release on GitHub.
   * Open https://github.com/OpenSlides/OpenSlides/releases/new
   * Choose tag x.y and wait on GitHub showing a green OK check.
   * For beta release: Activate option "This is a pre-release"
   * Click publish release.

7. Update website.

8. Update demo.openslides.org.

9. Announce release:
   * Send tweet via OpenSlides' [twitter account](https://twitter.com/openslides).