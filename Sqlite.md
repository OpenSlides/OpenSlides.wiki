# Edit database with sqlite

OpenSlides uses a SQLite database by default. The following examples should help to export and edit special tables manually from database with Firefox' Add-On "[SQLite Manager](https://addons.mozilla.org/de/firefox/addon/sqlite-manager/)".

## Delete all participants

### with SQLite Manager:
- run SQLite Manager from Firefox' Add-On menu
- open database.sqlite
- select table participant_user and click [Empty table]
- select table auth_user and click [Empty table]
- close SQLite Manager
- run (from OpenSlides root dir): ``python manage.py createsuperuser``
- run: ``python manage.py start``

## Export participants 

### with SQLite Manager:
- run SQLite Manager from Firefox' Add-On menu
- open database.sqlite
- select "run SQL" tab
- enter SQL query: ``SELECT * FROM participant_user, auth_user where participant_user.django_user_id == auth_user.id;``
- change action drop down list to save results as csv file

### with command line tool sqlite3:
```
$ sqlite3 database.sqlite
sqlite> .mode csv
sqlite> .header ON
sqlite> .output export_participants.csv
sqlite> SELECT * FROM participant_user, auth_user where participant_user.django_user_id == auth_user.id;
sqlite> .exit
```