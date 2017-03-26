_current release: 2.1-beta4 (2017-03-07)_

## What is new in OpenSlides 2.1?

### Table of Contents
[Support for multiple projectors](#support-for-different-projectors)  
[Inline editing of motions](#inline-editing-of-motions)  
[Change recommendations](#change-recommendations)  
[Line numbering](#line-numbering)  
[Motion text highlighting](#motion-text-highlighting)  
[Motion blocks](#motion-blocks)  
[Import of agenda items](#import-of-agenda-items)  
[New interface to manage group policy](#new-interface-to-manage-group-policy)  
[New CSV import layout](#new-csv-import-layout)  
[Current list of speakers](#project-the-current-list-of-speakers-as-overlay-or-slide)  
[New design for list views](#introduced-new-design-for-list-views)  
[Detailed German documentation](#detailed-german-documentation)  
[Miscellaneous ](#miscellaneous )  

### Support for multiple projectors
OpenSlides offers now the feature to display different slides on different projectors. For example you can project the current agenda item on one projector and the list of speakers on a second projector.

![](http://ftp.lyx.de/OpenSlides/Manage-projectors.png)

### Inline editing of motions
Motions can be edited inline (within the motion detail view) now. A separate motion edit dialog is optional and not required for text modifications.

![Inline editing](http://ftp.lyx.de/OpenSlides/Inline%20editing2.jpg)

### Change recommendations
It is now possible to set a recommendation of a committee for a motion. Recommendations are defined in the motion workflow.

![Recommendation](http://ftp.lyx.de/OpenSlides/Recommendation.png)

### Line numbering
Motion texts can get a line numbering. Each user can choose between 3 modes inside and outside numbering.

![](http://ftp.lyx.de/OpenSlides/Inline-numbering2.png)

### Motion text highlighting
Lines of motion text can now be highlighted and scrolled to:

**TODO:** Bug [#3153](https://github.com/OpenSlides/OpenSlides/issues/3153) must be fixed before OS 2.1.
![](http://ftp.lyx.de/OpenSlides/Line-highlighting.jpg)

### Motion blocks
With motion blocks it is possible to assign different motions into one block to follow the recommendations of each motion at once:  
![](http://ftp.lyx.de/OpenSlides/Motion-blocks.png)

### Import of agenda items
It is now possible to import agenda items from a CSV file:
![](http://ftp.lyx.de/OpenSlides/Agenda-import.jpg)

### New interface to manage group policy
The new groups policy managing systems provides a better overview and better usability:  
![](http://ftp.lyx.de/OpenSlides/Group-managing.png)

### New CSV import layout
The CSV files to import agenda, motions or users have now localized header lines. For example a German CVS file for agenda items looks now like this one (German header line):

`Titel,Text,Dauer,Kommentar,Interner Eintrag`  
`Begrüßung,Die Vereinsvorsitzende Frau Weise heißt sie herzlich willkommen.,0:15,Kommentar,`  
`Bericht des Vorstands,,0:20,,1`

In fact that we add new features the CSV layout has changed in many places. For instance you can now import users giving group names instead of ids:

` Title,Given name,Surname,Structure level,Participant number,Groups,Comment,Is active,Is present,Is a committee,Initial password`
`Dr.,Max,Mustermann,Berlin,1234567890,"Delegates, Staff",xyz,1,1,,`


### Project the current list of speakers as overlay or slide
If you are using only one projector you can project the current list of speakers as an overlay to see the content and the current list of speakers at the same time:

![Speakers' list overlay](http://ftp.lyx.de/OpenSlides/Speakers-list-overlay.png)

You also can project the current list of speakers as a slide giving assemblies which are using the multi-projector feature the possibility to split the content and the list of speakers up.

### Introduced new design for list views
OpenSlides has changed from a static table list to a more flexible list view layout. New filters are available for the lists to customize the view for your needs:

![Filtered participant list](http://ftp.lyx.de/OpenSlides/Filtered-participant-list.png)

It is now also possible to export only the filtered list.

### Detailed German documentation
OpenSlides has now a complete and detailed German documentation. It is available as
* [Book containing the tutorial for admins and the detailed function description](http://ftp.lyx.de/OpenSlides/OpenSlides-Handbuch.pdf)
* [Tutorial for users](http://ftp.lyx.de/OpenSlides/Tutorium-Teilnehmer.pdf)

### Miscellaneous
OpenSlides 2.1 offers also many other improvements that will improve its usability a lot:

#### Agenda:
- Added button to remove all speakers from a list of speakers.  
![](http://ftp.lyx.de/OpenSlides/remove-all-speakers.png)
- One can now create and edit agenda items as subitem: 

![Agenda Subitem](http://ftp.lyx.de/OpenSlides/Agenda%20Subitem.png)
- Added inline editing for comments and duration of agenda items.
- Added support for manage speakers on the current list of speakers view.
- List of speakers for hidden items is always visible.

#### Assignments:
- Removed unused assignment configuration to publish winner election results only.
- Added options to calculate percentages on different bases.

#### Core:
- Added support for big assemblies with lots of users.
- Moved custom slides to own app "topics". Renamed it to "Topic".
- Added button to clear the chatbox.
- Used pdfMake for clientside threaded generation of PDFs.
- Removed all QuickEdit menus and use inline editing in the lists directly.
- Added watching permissions in client and update the view immediately on changes.
- Switched to Roboto font in all templates.
- Better dialog handling. Show dialog just in forground without changing the state url.
- New CSV import form layout.

#### Projector:
- Set the projector language in the settings.
- Added smooth projector scroll.
- Added control for the resolution of the projectors.

#### Elections:
- Candidates are now sortable.
- Number of ballots printed can now be set in config.
- Added inline edit field for a specific hint on ballot papers.

#### Messages:
- It is now possible to display and edit projector messages with formatted text:  
![Messages](http://ftp.lyx.de/OpenSlides/Formatted-message.jpg)

#### Motions:
- Added origin field.
- Added button to sort and number all motions in a category.
- Added configurable fields for comments.
- Changed label of former state "committed a bill" to "referred to committee".
- Added options to calculate percentages on different bases.
- Added majority calculation.
- Used global config variable for preamble.
- Added DOCX export for motions.

#### Users:
- Added the flag 'is committee' to users and new default group Committees.
- Added field number.
- Added QR code in users access pdf.
- Added more multiselect actions for users to manage flags.
- Improved password reset view for administrators. Now the users password is set directly.
- The initial password is now unchangeable.

#### Settings:
- Added personal settings that could be configured in the `settings.py`.
- Add new personal settings to remove all whitespaces from motion identifier.
- Add new personal settings to allow amendments of amendments.

#### Other:
- [Django](https://en.wikipedia.org/wiki/Django_(web_framework)) 1.10 is now supported. Dropped support for Django 1.8 and 1.9.
- Removed configuration cache to support multiple threads or processes.
- Fixed bug, that the last change of a configuration value was not send via autoupdate.
- Security: Validate HTML strings from CKEditor against XSS attacks.
- Added template hooks for plugins (in item detail view and motion poll form).
- Used Django Channels instead of Tornado. Refactoring of the autoupdate process.
- Added new caching system with support for [Redis](https://en.wikipedia.org/wiki/Redis).
- Use CKEditor in settings for text markup.
- Accelerated startup process (send all data to the client after login).
- Removed our db-session backend and added possibility to use any django session backend.
- Added Russian translation (Thanks to Andreas Engler).


### Issues
There are still some known issues. For all issues and pull requests see: https://github.com/OpenSlides/OpenSlides/milestones/2.1

### Changelog
For more details and technical information about this release please take a look at [the changelog](https://github.com/OpenSlides/OpenSlides/blob/master/CHANGELOG).