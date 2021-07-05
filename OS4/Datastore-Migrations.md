WIP!

Assumptions:
- Migrations can only be done, when the DS is offline.

Changes to the Writer:
- Add integer column `version` to the `position` column. Every event belonging to a position now has a version.
- Lazyload `max(version)` when writing into `positions` and always use this version. Can be done once since it  Services writing into the DS cannot change the version.


