_current release: 2.1-beta3 (2017-02-11)_

## What is new in OpenSlides 2.1?

### Table of Contents
[Support for different projectors](#support-for-different-projectors)  
[Inline editing of motions](#inline-editing-of-motions)  
[Change recommendations](#change-recommendations)  
[Line numbering](#line-numbering)  
[Motion text highlighting](#motion-text-highlighting)  
[Motion blocks](#motion-blocks)  
[Import of agenda items](#import-of-agenda-items)  
[New interface to manage group policy](#new-interface-to-manage-group-policy)  
[New CSV import layout](#new-CSV-import-layout)  
[Detailed German documentation](#detailed-german-documentation)  
[Miscellaneous ](#miscellaneous )  

### Support for different projectors
OpenSlides offers now the feature to display different things on different projectors. For example you can display the current topic on one projector and the list of speakers for this topic on a second projector.
![](http://ftp.lyx.de/OpenSlides/Manage-projectors.png)

### Inline editing of motions
Motions can now be edited live. That means that a motion can be changed while it is displayed. This new feature is called _Inline editing_. This way it is for example possible to highlight proposed changes during the assembly. This is for example useful if there are contrary motions to change a motion text:  
![](http://ftp.lyx.de/OpenSlides/Inline%20editing.jpg)

### Change recommendations
It is now possible to add recommendations to a motion:  
![Recommendation2](http://ftp.lyx.de/OpenSlides/Recommendation2.png)

### Line numbering
Motion texts can now numbered. One can choose between inside and outside numbering:  
![](http://ftp.lyx.de/OpenSlides/Inline-numbering.png)

### Motion text highlighting
Lines of motion text can now be highlighted:  
![](http://ftp.lyx.de/OpenSlides/Line-highlighting.png)

### Motion blocks
With motion blocks it is possible to assign different motions into one block to follow the recommendations of each motion at once:  
![](http://ftp.lyx.de/OpenSlides/Motion-blocks.png)

### Import of agenda items
It is now possible to import agenda items from a CSV file:
![](http://ftp.lyx.de/OpenSlides/Agenda-import.png)

### New interface to manage group policy
The new groups policy managing systems provides a better overview and better usability:  
![](http://ftp.lyx.de/OpenSlides/Group-managing.png)

### New CSV import layout
The CSV files to import agenda, motions or users have now localized header lines. For example a German CVS file for agenda items looks now like this one (German header line):

`Titel,Text,Dauer,Kommentar,Interner Eintrag`  
`Begrüßung,Die Vereinsvorsitzende Frau Weise heißt sie herzlich willkommen.,0:15,Kommentar,`  
`Bericht des Vorstands,,0:20,,1`

### Detailed German documentation
OpenSlides has now a complete and detailed German documentation. It is available as
* [Book containing the tutorial for admins and the detailed function description](http://ftp.lyx.de/OpenSlides/OpenSlides-Handbuch.pdf)
* [Detailed function description manual](http://ftp.lyx.de/OpenSlides/Abschnitt_Einzelne-Funktionen.pdf)

### Miscellaneous
OpenSlides 2.1 offers also many other improvements that will improve its usability a lot:

#### Agenda:
- Added button to remove all speakers from a list of speakers.  
![](http://ftp.lyx.de/OpenSlides/remove-all-speakers.png)
- One can now create and edit agenda items as subitem:  
![Agenda Subitem](http://ftp.lyx.de/OpenSlides/Agenda%20Subitem2.png)

#### Assignments:
- Remove unused assignment configuration to publish winner election results only.
- Added options to calculate percentages on different bases.

#### Core:
- Added support for big assemblies with lots of users.
- Added HTML support for messages on the projector.
- Moved custom slides to own app "topics". Renamed it to "Topic".
- Added an overlay for the current list of speakers.
- Added button to clear the chatbox.

#### Elections:
- Candidates are now sortable.
- Number of ballots printed can now be set in config.

#### Messages:
- It is now possible to display messages in formatted text:  
![Messages](http://ftp.lyx.de/OpenSlides/Formatted-message.jpg)

#### Motions:
- Added origin field.
- Added button to sort and number all motions in a category.
- Introduced pdfMake for clientside generation of PDFs.
- Added configurable fields for comments.
- Changed label of former state "committed a bill" to "referred to committee".
- Added options to calculate percentages on different bases.
- Added majority calculation.

#### Users:
- Added field is_committee and new default group Committees.
- Added field number.
- Added QR code in users access pdf.

#### Other:
- [Django](https://en.wikipedia.org/wiki/Django_(web_framework)) 1.10 is now supported. Dropped support for Django 1.8 and 1.9.
- Removed configuration cache to support multiple threads or processes.
- Fixed bug, that the last change of a configuration value was not send via autoupdate.
- Added template hooks for plugins (in item detail view and motion poll form).
- Used Django Channels instead of Tornado. Refactoring of the autoupdate process.
- Added new caching system with support for [Redis](https://en.wikipedia.org/wiki/Redis).
- Use CKEditor in settings for text markup.

#### TODO:

These issues have to be sorted into the categories above:
- Set the projector language in the settings.
- Use a separate dialog with CKEditor for editing projector messages.
- Cache the group with their permissions.
- Removed our db-session backend and added possibility to use any django session backend.
- Added smooth projector scroll.
- Added watching permissions in client and change the view immediately on changes.
- Added projection support for change recommendations.
- Add new personal settings to remove all whitespaces from motion identifier.
- Add new personal settings to allow amendments of amendments.
- Added inline editing for comments.
- Added more multiselect actions for users.
- Accelerated startup process (send all data to the client after login).


### Issues
There are still some known issues. For all issues and pull requests see: https://github.com/OpenSlides/OpenSlides/milestones/2.1