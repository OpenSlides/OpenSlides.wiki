Steps to make an OpenSlides release:

1. Check metadata files:
  * Check `AUTHORS`.
  * Check `CHANGELOG` entries.
  * Check `LICENSE`.
  * Check `README.rst`.
  * Check server requirements (`production.txt` and `big_mode.txt`).
  * Check client requirements (`client/package.json`)
  * Check `setup.py`.
  * Check `MANIFEST.in`.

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

7. Build tar.gz archive:
  * Change to somewhere in your home directory.
  * Build tar.gz. The release package will be created in `dist/openslides-x.y.tar.gz`:

          $ git clone git://github.com/OpenSlides/OpenSlides.git release-x.y
          $ cd release-x.y
          $ git checkout x.y
          $ cd client
          $ npm install
          $ npm run build
          $ find . -type f -name "*.pyc" -o -name "*.swp" -o -name "*.swo" -o -name "*~" | grep -v "./node_modules"  # Checks that there are no temporary files.
          $ python3 --version  # This should return Python >= 3.4
          $ python3 setup.py sdist

  * Check that the tar.gz does not contain temporary files, see above.

8. Test tar.gz archive:
  * Change to some empty directory.
  * Run the following commands, the server should start successfully. Check version view: `http://localhost:8000/legalnotice`. The correct version number should appear:

          $ python3 -m venv .venv
          $ source .venv/bin/activate
          (.venv)$ pip install path/to/openslides-x.y.tar.gz
          (.venv)$ openslides start --local-installation

  * Check also the global installation:

          (.venv)$ openslides start  # Note: Remove old .config/openslides and .locale/share/openslides!

9. Test tar.gz on Windows:

          $ pip install openslides-x.y.tar.gz

10. Create OpenPGP signatures:

        $ gpg --detach-sign openslides-x.y.tar.gz

11. Upload following files to http://files.openslides.org/:

        releases/x.y/openslides-x.y.tar.gz
        releases/x.y/openslides-x.y.tar.gz.sig

12. Update PyPI and upload package to PyPI:

        $ python3 setup.py sdist bdist_wheel
        $ pip install twine
        $ twine upload --repository-url https://test.pypi.org/legacy/ dist/openslides-x.y*  # for testing, note: also *.sig file!
        $ twine upload --repository-url https://upload.pypi.org/legacy/ dist/openslides-x.y*  

  Or manually:
  * Open https://pypi.python.org/pypi/openslides and login.
  * Click [edit] in navigation.
  * Select `PKG-INFO` from tar.gz build dir `./openslides.egg-info/PKG-INFO` for upload (step 6).
  * Click [Add Package info].
  * Click [files] in navigation.
  * Select `openslides-x.y.tar.gz` and File Type `Source`.
  * Click [Upload new File].
  * Check [releases] and hide older releases.

13. Update website:
  * Update link to the uploaded packages in the download section.

14. Update demo.openslides.org.

15. Announce release:
  * Send announcement email to announcement@openslides.org with CC to users-de@openslides.org and users-en@openslides.org.
  * Send tweet via OpenSlides' [twitter account](https://twitter.com/openslides).