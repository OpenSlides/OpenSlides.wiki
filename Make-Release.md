Steps to make an OpenSlides release:

1. Check metadata files
  * Check `CHANGELOG` entries
  * Check `README.txt`
  * Check `INSTALL.txt`
  * Check `THANKS`
  * Check `requirements.txt` and `requirements_production.txt`
  * Check `setup.py`

2. Create release commit:
  * `openslides/__init__.py`: Check version number, set `RELEASE=True`
  * `README.txt`: Check version number, set release date
  * `CHANGELOG`: Check version number, set release date (stable release only)

2a. Create next commit:
  * `openslides/__init__.py`:  Update version number, set `RELEASE=False`
  * `README.txt`: Update version number, remove release date (`unreleased`)
  * `CHANGELOG`: Update version number, remove release date (`unreleased`) (stable release only)

2b. Pull request:
  * Send pull request to OpenSlides/OpenSlides master
  * Check pull request
  * Merge pull request

2c. Tag release commit
```
$ git checkout <commit_id>
$ git tag x.y
$ git push --tags git@github.com:OpenSlides/OpenSlides.git #Needs write access to upstream!
```

3. Build tar.gz:
```
$ git clone git://github.com/OpenSlides/OpenSlides.git release-x.y
$ cd release-x.y
$ python setup.py sdist
```
=> release package: `dist/openslides-x.y.tar.gz`

4. Test tar.gz
```
$ virtualenv .venv
$ source .venv/bin/activate
$ pip install path/to/openslides-x.y.tar.gz
$ rm -r .config/openslides/ && rm -r .local/share/openslides/
$ openslides
```

5. Build portable (on Windows only):
  * First, check if all required packages are installed (`easy_install -Z ..`); see also `extras/win32-portable/create_portable.txt`
```
$ git clone git://github.com/OpenSlides/OpenSlides.git release-x.y
$ cd release-x.y
$ python extras\win32-portable\prepare_portable.py
```
=> release package: `dist/openslides-x.y-portable.zip`

6. Test portable
 * Unzip `openslides-x.y-portable.zip`
 * Run `openslides.exe`
 * Check if `openslides/`diretory with settings and database is created.

7. Copy files in local download directory of http://files.openslides.org/ for upload later:
```
openslides-x.y.tar.gz
openslides-x.y-portable.zip
INSTALL-x.y.txt
```

8. Create checksums (sha1sum):
```
$ sha1sum *x.y* >> sha1sums.txt
$ rm sha1sums.txt.sig
$ gpg --detach-sign sha1sums.txt
```

9. Upload following files to http://files.openslides.org/ :
```
openslides-x.y.tar.gz
openslides-x.y-portable.zip
INSTALL-x.y.txt
sha1sums.txt
sha1sums.txt.sig
```