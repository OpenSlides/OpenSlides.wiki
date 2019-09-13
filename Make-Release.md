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
          $ yarn
          $ node_modules/.bin/gulp --production  # This is important because the files are not minified by default.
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

9. Build portable (on Windows only):
  * See README from https://github.com/OpenSlides/openslides-portable/

          $ pip install openslides-x.y.tar.gz
          $ pip install openslides-gui
          Install pywin32
          $ python3 make_portable.py  # Ensure using newest version of Python 3.4

10. Test portable:
  * Unzip `openslides-x.y-portable.zip`.
  * Run `openslides.exe` and start server.
  * Check version view: `http://localhost:8000/legalnotice`. The correct version number should appear.
  * Check whether `openslides/`diretory with settings and database is created.
  * Check version info of openslides.exe file.

11. Copy files in local download directory of http://files.openslides.org/ for upload later:

        openslides-x.y.tar.gz
        openslides-x.y-portable.zip

    Upload openslides-gui and openslides-portable releases to http://files.openslides.org/plugins/.

12. Create OpenPGP signatures:

        $ gpg --detach-sign openslides-x.y.tar.gz
        $ gpg --detach-sign openslides-x.y-portable.zip

13. Upload following files to http://files.openslides.org/:

        releases/x.y/openslides-x.y.tar.gz
        releases/x.y/openslides-x.y.tar.gz.sig
        releases/x.y/openslides-x.y-portable.zip
        releases/x.y/openslides-x.y-portable.zip.sig

14. Update PyPI and upload package to PyPI:

        $ python3 setup.py sdist bdist_wheel
        $ pip install twine
        $ twine upload --repository-url https://test.pypi.org/legacy/ dist/openslides-x.y*  # for testing
        $ twine upload dist/openslides-x.y*  

  Or manually:
  * Open https://pypi.python.org/pypi/openslides and login.
  * Click [edit] in navigation.
  * Select `PKG-INFO` from tar.gz build dir `./openslides.egg-info/PKG-INFO` for upload (step 6).
  * Click [Add Package info].
  * Click [files] in navigation.
  * Select `openslides-x.y.tar.gz` and File Type `Source`.
  * Click [Upload new File].
  * Check [releases] and hide older releases.

15. Update website:
  * Update link to the uploaded packages in the download section.

16. Update demo.openslides.org.

17. Announce release:
  * Send announcement email to announcement@openslides.org with CC to users-de@openslides.org and users-en@openslides.org.
  * Send tweet via OpenSlides' [twitter account](https://twitter.com/openslides).

---
For openslides-portable release x.y use:

        $ git archive --format=tar.gz --prefix=openslides-portable-script/ x.y > openslides-portable-script-x.y.tar.gz

and publish under http://files.openslides.org/plugins/