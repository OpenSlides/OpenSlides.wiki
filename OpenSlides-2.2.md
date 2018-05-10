## What is new in OpenSlides 2.2?

### Table of Contents
* [Support for custom projector and PDF logos](#support-for-custom-projector-and-PDF-logos) 
* [New export dialog for motions](#new-export-dialog-for-motions)
* [Live display of change recommendations](#live-display-of-change-recommendations)
* [Selection how to display changed motions](#selection-how-to-display-changed-motions)
* [Personal notes for motions](#personal-notes-for-motions)
* [Better navigation between motions](#better-navigation-between-motions)
* [Send emails with login data](#send-emails-with-login-data)
* [Show countdown in fullscreen](#show-countdown-in-fullscreen)
* [Miscellaneous ](#miscellaneous) 

### Support for custom projector and PDF logos

You can now upload an image file and use it as logo for the projector, or for PDFs like the ballot paper.

![](http://ftp.lyx.de/OpenSlides/2-2/Projector-Logo.png)

### New export dialog for motions

The new dialog to export motions allow you to choose between different file type and options.

![](http://ftp.lyx.de/OpenSlides/2-2/Export-Motions-Dialog.png)

### Live display of change recommendations

You can now display spontaneous change recommendations to the audience. This is very helpful if there are for example two or more different motions to change the same sentence of a motion.
In this example there are two motions:
![](http://ftp.lyx.de/OpenSlides/2-2/Live-display-changes.png)

One is to replace the word "is" by "should have been", one is to replace it by "was". To inform the audience the motion text can be modified via inline editing and these modifications are now also displayed immediately

### Selection how to display changed motions

You can now choose what version of a changed motion is displayed in the edit window:

![](http://ftp.lyx.de/OpenSlides/2-2/How-Motion-edit-display.png)

or the projector:

![](http://ftp.lyx.de/OpenSlides/2-2/How-Motion-display.png)

### Personal notes for motions

Users can now enter a personal note at the bottom of the page of a motion via inline editing.

![](http://ftp.lyx.de/OpenSlides/2-2/Personal-Note-Motion.png)

### Better navigation between motions

There are now buttons on top of the motion page to jump between motions:

![](http://ftp.lyx.de/OpenSlides/2-2/Motion-navigation.png)

With them you don't have to jump back to the motion list to get to the next motion.

### Send emails with login data from OpenSlides

It is now possible to import users with their email. In the OpenSlides settings you can specify how the mail with the login data to the users should look like:

![](http://ftp.lyx.de/OpenSlides/2-2/Email-Settings.png)

### Show countdown in fullscreen

Countdowns can now also be shown fullscreen in a new browser tab.

![](http://ftp.lyx.de/OpenSlides/2-2/Countdown-Fullscreen.png)

### Miscellaneous
OpenSlides 2.2 offers also many other improvements:

#### Agenda:
- The agenda can now also be exported as DOCX.
- New permission for managing lists of speakers.
- Speakers can be marked with a black star:<br/>![](http://ftp.lyx.de/OpenSlides/2-2/Mark-Speaker.png)<br/>The star appears in the projector behind the name
- Agenda items can be marked as _internal_ to hide them in the projected agenda list.
- New setting to hide internal agenda items when projecting subitems.
- New setting to enable numbering of agenda items.

#### Motions:
- All filters are available in one menu bar and there is a new filter
  for amendments:<br/>![](http://ftp.lyx.de/OpenSlides/2-2/Motion-List-Filters.png)
- Change recommendations are now also possible for the motion title.
- Inline editing is now also possible for motion reasons.
- Support to export motions in a ZIP archive.
- New change recommendation type _other_.
- PDF export for personal note and comments.
- Own motions can be deleted.
- Warning message if an edit dialog was already opened by another
  client.
- New setting how categories are sorted in the PDF/DOCX export.
- Added multiselect filter for motion comments [#3372].
- Added support for pinning personal notes to the window [#3360].
- Clear identifier on state reset [#3356].
- New config options to hide reason, recommendation and meta
  information box on projector [#3432, #3692].
- Show motion identifier in (current) list of speakers.
- Improved the multiselect state filter [#3459].
- Reference to motions by id in state and recommendation special field.
- Log which comment was updated  [#3569].
- Split up 'can_see_and_manage_comments' permission in two seperate
  ones [#3565].
- Added (shortened) motion title to motion block slide [#3700].

#### Elections:
- If there are too many elections the ist of elections will be split to several pages.

#### Users:
- 

#### Files:
- 

#### Projector:
- 

#### Settings:
- New setting to specify the alignment of the page number PDFs.

#### Core:
- New startup cache for each user to improve performance
- Performance improvement for ZIP file creation


All issues and pull requests of OpenSlides 2.2: https://github.com/OpenSlides/OpenSlides/milestones/2.2

For more details and technical information about this release please take a look at the [CHANGELOG](https://github.com/OpenSlides/OpenSlides/blob/master/CHANGELOG).