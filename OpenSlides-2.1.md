_unreleased (This pages is a draft.)_

## What’s new in OpenSlides 2.1?

### Online editing of motions
Motions can now be edited live. That means that a motion can be changed while it is displayed. This new feature is called Inline editing. This way it is for example possible to highlight proposed changes during the assembly. This is for example useful if there are contrary motions to change a motion text:

![](http://ftp.lyx.de/OpenSlides/Inline%20editing.jpg)

### Change recommendations
It is now possible to add recommendations to a motion:

![](http://ftp.lyx.de/OpenSlides/Recommendation.png)

### Line numbering
Motion texts can now numbered. One can choose between inside and outside numbering:
![](http://ftp.lyx.de/OpenSlides/Inline-numbering.png)

### Motion text highlighting
Lines of motion text can now be highlighted:



### Agenda:
- Added button to remove all speakers from a list of speakers.
- Added option to create or edit agenda items as subitems of others.

### Assignments:
- Remove unused assignment config to publish winner election results only.
- Added options to calculate percentages on different bases.

### Core:
- Added support for big assemblies with lots of users.
- Added HTML support for messages on the projector.
- Moved custom slides to own app "topics". Renamed it to "Topic".
- Added support for multiple projectors.
- Added an overlay for the current list of speakers.
- Added button to clear the chatbox.

### Motions:
- Added origin field.
- Added button to sort and number all motions in a category.
- Introduced pdfMake for clientside generation of PDFs.
- Added configurable fields for comments.
- Added recommendations for motions.
- Changed label of former state "commited a bill" to "refered to committee".
- Added options to calculate percentages on different bases.
- Added majority calculation.
- Added blocks for motions which can set as agenda item.
  Set states for multiple motions of a motion block by following
  the recommendations of each motion.

### Users:
- Added field is_committee and new default group Committees.
- Added field number.
- Added new matrix-interface for managing groups and their permissions.

### Other:
- Django 1.10 is now supported. Dropped support for Django 1.8 and 1.9.
- Removed config cache to support multiple threads or processes.
- Fixed bug, that the last change of a config value was not send via autoupdate.
- Added template hooks for plugins (in item detail view and motion poll form).
- Used Django Channels instead of Tornado. Refactoring of the autoupdate process.
- Added new caching system with support for Redis.

All issues and pull requests: https://github.com/OpenSlides/OpenSlides/milestones/2.1