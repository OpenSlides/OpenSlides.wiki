WIP!

Assumptions:
1) Migrations can only be done when the DS is offline, so the migration do not need locking the Datastore.
2) Accessing positions with an outdated version, non-migrated data is returned.
3) The history is not migrated
4) Migrations cannot be undone

Features:
- It is possible to migrate parts of the Datastore, e.g. just one collection.
- It is possible to migrate on a per-meeting basis.
- It is recommended, that the migration result is just the actual changed data to not flood the DS with unnecessary "updates".
- Migrations can be applied to an arbitrary position.

Rationale:
- Assumption 1: Since the migrations result in a new position, it technically could be done live. But this requires nothing else to use the Datastore since this update would be lost (or the migration fails due to completely locked collections, ...). The migrations also must not keep track of locking fields, which make them easier.
- Assumption 3: This is not possible since the already processed data by the actions (backend) is saved. When migration an early position, the subsequent events may enter invalid data since the data was generated with an old version of the backend. Only the current position can be updated since the backend subsequently operates on the fresh data and also has updated coded which is compatible to the migrated data.

Changes to the Writer:
- Add integer column `version` to the `position` column. Every event belonging to a position now has a version.
- Lazyload `max(version)` when writing into `positions` and always use this version. Can be done once since services writing into the DS cannot change the version.

How does the migrations work:
- A new module `migrations` in the Datastore. It builds a framework around the Datastore:
  * Sets up an environment to execute migrations
  * The client code (probably located in the backend) can register a function (class, ...) for each version. Must be sequential from 1 to n.
  * Has a function to execute the migrations. It will execute the migrations in order with a higher version as the current DS version.
- The result of each migration is data to write into the DS.
- For each migration one position is created
- The migration module gives a possibility to add/delete models
- The migration module provides nices functions to access data (wrapper around the request classes; already json (dict/list) formatted).
- The migration module provides a comprehensible data structure for migration results, which must be converted into a final write request.

Optional improvements and features that can be done later:
- When accessing an older position, optional migrations can be executed.
