Steps to make an OpenSlides release:

1. Check metadata files:
  * Check `CHANGELOG` entries.
  * Check `AUTHORS`.
  * Check `README.rst`.
  * Check `requirements.txt` and `requirements_production.txt`.
  * Check `setup.py`.
  * Check `MANIFEST.in`.

2. Create release commit:
  * Clear working directory and create a new branch.
  * Edit `openslides/__init__.py`: Check version number and set `RELEASE=True`.
  * Edit `CHANGELOG`: Check version number and set release date (stable release only).
  * Create commit: `$ git commit --all --message="Release x.y"`.

3. Create next commit:
  * Edit `openslides/__init__.py`:  Update version number and set `RELEASE=False`.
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

6. Build tar.gz archive:
  * Change to somewhere in your home directory.
  * Build tar.gz. The release package will be created in `dist/openslides-x.y.tar.gz`:

          $ git clone git://github.com/OpenSlides/OpenSlides.git release-x.y
          $ cd release-x.y
          $ git checkout x.y
          $ python setup.py sdist  # Ensure using newest version of Python 2.7

7. Test tar.gz archive:
  * Change to some empty directory.
  * Run the following commands, the server should start successfully. Check version view: `http://<ip-address>:<port>/version/`. The correct version number should appear:

          $ virtualenv .virtualenv
          $ source .virtualenv/bin/activate
          (.virtualenv)$ pip install path/to/openslides-x.y.tar.gz
          (.virtualenv)$ openslides create-dev-settings
          (.virtualenv)$ openslides start -s settings.py

8. Build portable (on Windows only):
  * First, check if all required packages are installed and up to date (`easy_install -Z ...`); use explicit install, see `requirements_production.txt`; see also `extras/win32-portable/create_portable.txt`.
  * Change to somewhere in your home directory.
  * Build portable. The release package is created in `dist/openslides-x.y-portable.zip`:

          $ git clone git://github.com/OpenSlides/OpenSlides.git release-x.y
          $ cd release-x.y
          $ git checkout x.y
          $ python extras\win32-portable\prepare_portable.py  # Ensure using newest version of Python 2.7

9. Test portable:
 * Unzip `openslides-x.y-portable.zip`.
 * Run `openslides.exe`.
 * Now the server should start successfully.
 * Check version view: `http://<ip-address>:<port>/version/`. The correct version number should appear.
 * Check whether `openslides/`diretory with settings and database is created.
 * Check version info of openslides.exe file.

10. Copy files in local download directory of http://files.openslides.org/ for upload later:

        openslides-x.y.tar.gz
        openslides-x.y-portable.zip

11. Create checksums (sha1sum):

        $ sha1sum *x.y* >> sha1sums.txt

12. Create OpenPGP signatures:

        $ gpg --detach-sign openslides-x.y.tar.gz
        $ gpg --detach-sign openslides-x.y-portable.zip

13. Upload following files to http://files.openslides.org/:

        releases/x.y/openslides-x.y.tar.gz
        releases/x.y/openslides-x.y.tar.gz.sig
        releases/x.y/openslides-x.y-portable.zip
        releases/x.y/openslides-x.y-portable.zip.sig
        releases/x.y/sha1sums.txt

14. Update PyPI and upload package to PyPI:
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