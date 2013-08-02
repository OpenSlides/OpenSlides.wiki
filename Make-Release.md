Steps to make an OpenSlides release:

1. Check metadata files:
  * Check `CHANGELOG` entries.
  * Check `AUTHORS`.
  * Check `README.txt`.
  * Check `INSTALL.txt`.
  * Check `THANKS`.
  * Check `requirements.txt` and `requirements_production.txt`.
  * Check `setup.py`.
  * Check `MANIFEST.in`.

2. Create release commit:
  * Clear working directory, create a new branch.
  * `openslides/__init__.py`: Check version number, set `RELEASE=True`.
  * `README.txt`: Check version number, set release date.
  * `CHANGELOG`: Check version number, set release date (stable release only).
  * Create commit: `$ git commit --all --message="Release x.y"`.

3. Create next commit:
  * `openslides/__init__.py`:  Update version number, set `RELEASE=False`.
  * `README.txt`: Update version number, remove release date `(unreleased)`.
  * `CHANGELOG`: Write new headline with new version number and release date `(unreleased)` (stable release only).
  * Create commit: `$ git commit --all --message="Update version to x.y-dev"`.

4. Pull request:
  * Push commits to own github repository: `$ git push <repository> <branch>`.
  * Send pull request to OpenSlides/OpenSlides master.
  * Check pull request.
  * Merge pull request.

5. Tag release commit and push it to github. Use an annotated tag and care of the tagger's email address:
```bash
$ git checkout <release_commit_id>  # Normally git checkout HEAD~1 should do it
$ git tag --annotate x.y --message="OpenSlides x.y"  # Beware of the tagger's email address
$ git show x.y  # Check tagger and his email address
$ git push --dry-run git@github.com:OpenSlides/OpenSlides.git x.y # Needs write access to upstream
$ git push git@github.com:OpenSlides/OpenSlides.git x.y # Needs write access to upstream
```

6. Build tar.gz:
  * Change to somewhere in your home directory.
  * Build tar.gz:
```bash
$ git clone git://github.com/OpenSlides/OpenSlides.git release-x.y
$ cd release-x.y
$ git checkout x.y
$ python setup.py sdist  # Ensure using newest version of Python 2.7
```
  * The release package is created in `dist/openslides-x.y.tar.gz`.

7. Test tar.gz
  * Change to some empty directory.
```bash
$ virtualenv .venv
(.venv)$ source .venv/bin/activate
(.venv)$ pip install path/to/openslides-x.y.tar.gz
(.venv)$ rm -r ~/.config/openslides/ && rm -r ~/.local/share/openslides/ # Deletes existing settings and database directory, check path before
(.venv)$ openslides
```
  * Now the server should start successfully.
  * Check version view: `http://<ip-address>:<port>/version/`. The correct version number should appear.

8. Build portable (on Windows only):
  * First, check if all required packages are installed and up to date (`easy_install -Z ...`); use explicit install, see `requirements_production.txt`; see also `extras/win32-portable/create_portable.txt`.
  * Change to somewhere in your home directory.
  * Build portable:
```bash
$ git clone git://github.com/OpenSlides/OpenSlides.git release-x.y
$ cd release-x.y
$ git checkout x.y
$ python extras\win32-portable\prepare_portable.py  # Ensure using newest version of Python 2.7
```
  * The release package is created in `dist/openslides-x.y-portable.zip`.

9. Test portable:
 * Unzip `openslides-x.y-portable.zip`.
 * Run `openslides.exe`.
 * Now the server should start successfully.
 * Check version view: `http://<ip-address>:<port>/version/`. The correct version number should appear.
 * Check whether `openslides/`diretory with settings and database is created.

10. Copy files in local download directory of http://files.openslides.org/ for upload later:
```text
openslides-x.y.tar.gz
openslides-x.y-portable.zip
INSTALL-x.y.txt
```

11. Create checksums (sha1sum):
```bash
$ sha1sum *x.y* >> sha1sums.txt
$ rm sha1sums.txt.sig
$ gpg --detach-sign sha1sums.txt
```

12. Upload following files to http://files.openslides.org/ :
```text
openslides-x.y.tar.gz
openslides-x.y-portable.zip
INSTALL-x.y.txt
sha1sums.txt
sha1sums.txt.sig
```

13. Update PyPI and upload package to PyPI.
 * Open https://pypi.python.org/pypi/openslides and login.
 * Click [edit] in navigation.
 * Select `PKG-INFO` from tar.gz build dir `./openslides.egg-info/PKG-INFO` for upload (step 6).
 * Click [Add Package info].
 * Click [files] in navigation.
 * Select `openslides-x.y.tar.gz` and File Type `Source`.
 * Click [Upload new File].
 * Check [releases] and hide older releases.

14. Update website:
 * Update link to the uploaded packages in the download section.

15. Update demo.openslides.org

16. Announce release:
 * Send announcement email to announcement@openslides.org with CC to users-de@openslides.org and users-en@openslides.org.
 * Send tweet via OpenSlides' [twitter account](https://twitter.com/openslides).

