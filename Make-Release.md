Steps to make an OpenSlides release:

1. Release commit and edit following files:
 * `openslides/__init__.py`: Set version number, set `RELEASE=True`
 * `README.txt`: Update version number and release date (stable release only)
  * `CHANGELOG`: Add Changelog entries, update version number and release date (stable release only)
  * `requirements.txt`: check

2. Tag HEAD
```
$ git tag x.y HEAD
$ git push --tags git@github.com:OpenSlides/OpenSlides.git #needs write access to upstream!
```

3. Build tar.gz:
```
$ git clone git://github.com/OpenSlides/OpenSlides.git release-x.y
$ cd release-x.y
$ python setup.py sdist
```
=> release package: `dist/openslides-x.y.tar.gz`

4. Test tar.gz:
```
$ virtualenv --no-site-packages .venv
$ . .venv/bin/activate
$ pip install openslides-x.y.tar.gz
$ openslides
```

5. Build portable (on Windows only):
 * First, check if all required packages are installed (`easy_install -Z ..`); see also `extras/win32-portable/create_portable.txt`
```
$ git clone git://github.com/OpenSlides/OpenSlides.git release-x.y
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