## What is new in OpenSlides 2.2?

### Table of Contents
* [Support for custom projector and PDF logos](#support-for-custom-projector-and-PDF-logos) 
* [New export dialog for motions](#new-export-dialog-for-motions)
* [Live display of change recommendations](#live-display-of-change-recommendations)
* [Selection how to display changed motions](#selection-how-to-display-changed-motions)
* [Personal notes for motions](#personal-notes-for-motions)
* [Send emails with login data](#send-emails-with-login-data)
* [Improved dialog to upload files](#improved-dialog-to-upload-files)
* [Custom translations](#custom-translations)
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

### Send emails with login data from OpenSlides

It is now possible to import users with their email. In the OpenSlides settings you can specify how the mail with the login data to the users should look like:

![](http://ftp.lyx.de/OpenSlides/2-2/Email-Settings2.png)

### Improved dialog to upload files

With the new dialog files can be uploaded by drag'n drop and the title can be changed before the file is uploaded:

![](http://ftp.lyx.de/OpenSlides/2-2/File-Upload-Dialog.png)

### Custom translations

Labels, button names etc. can now be translated to fulfill your needs. The translation is done in the new settings menu _Custom translations_:

![](http://ftp.lyx.de/OpenSlides/2-2/Custom-translation.png)

### Miscellaneous
OpenSlides 2.2 offers also many other improvements:

#### Countdown:
- Countdowns can now also be shown fullscreen in a new browser tab.<br/>![](http://ftp.lyx.de/OpenSlides/2-2/Countdown-Fullscreen.png)

#### Agenda:
- The agenda can now also be exported as DOCX.
- New permission for managing lists of speakers.
- Speakers can be marked with a black star:<br/>![](http://ftp.lyx.de/OpenSlides/2-2/Mark-Speaker.png)<br/>The star appears in the projector behind the name
- Agenda items can be marked as _internal_ to hide them in the projected agenda list.
- New setting to hide internal agenda items when projecting subitems.
- New setting to enable numbering of agenda items.

#### Motions:
- All filters are available in one menu bar and there is a new filter for amendments:<br/>![](http://ftp.lyx.de/OpenSlides/2-2/Motion-List-Filters2.png)
- There are now buttons on top of the motion page to jump between motions:<br/>![](http://ftp.lyx.de/OpenSlides/2-2/Motion-navigation.png)<br/>With them you don't have to jump back to the motion list to get to the next motion.
- Change recommendations are now also possible for the motion title.
- Inline editing is now also possible for motion reasons.
- Support to export motions in a ZIP archive.
- New change recommendation type _other_.
- PDF export for personal note and comments.
- Own motions can be deleted.
- New setting how categories are sorted in the PDF/DOCX export.
- New settings to hide reason, recommendation and meta information box in the projector.
- Improved the filter for the state of motions.
- New filter for motion comments.

#### Elections:
- If there are too many elections the list of elections will be split to several pages.

#### Users:
- There is a new admin user group.
- User without permission to see users can now see agenda item speakers, motion submitters and supporters, assignment candidates, mediafile uploader and chat message users if they have the respective permissions.
- Added support for password validation using Django or custom validators e.g. for minimum password length.
- Added option to enable updating the last_login field in the database. The default is now disabled [#3400].
- Hide password in change password view [#3417].
- Added a change presence view [#3496].

#### Files:
- Custom CKEditor plugin for browsing media files.
- Images are always projected in fullscreen.
- Protect mediafiles for forbidden access.

#### Settings:
- New setting to specify the alignment of the page number PDFs.
- New setting for standard font size in PDFs.

#### Core:
- New startup cache for each user to improve performance
- Performance improvement for ZIP file creation
- No reload on logoff. OpenSlides is now a full single page application.
- Added notify system [#3212].
- Enhanced performance esp. for server restart and first connection of all
  clients by refactoring autoupdate, Collection and AccessPermission [#3223, #3539].
- Improved reconnect handling if the server was flushed [#3297].
- Highlight list entries in a light blue, if a related object is projected
  (e. g. a list of speakers of a motion) [#3301].
- Select the projector resolution with a slider and an aspect ratio [#3311].
- Delay the 'could not load projector' error 3 seconds to not irritate users
  with a slow internet connection [#3323].
- Added config for disabling header and footer in the projector [#3357].
- Updated CKEditor to 4.7.
- Reduced ckeditor toolbar for inline editing [#3368].
- Added dynamic webpage title [#3404].
- Added caching for the index views [#3419, #3424].
- Added projector prioritization [#3425].
- Use native twisted mode for daphne [#3487].
- Saved language selection to session storage [#3543].
- Set default of projector resolution to 1220x915 [#2549].
- Removed unnecessary OPTIONS request in config [#3541].
- Added possibility to upload custom fonts for projector and pdf [#3568].
- Use custom format cleanup plugin for CKEditor.
- Reset scroll level for each new projection.
- Scroll to top on every state change.
- Added pagination on top of lists.


All issues and pull requests of OpenSlides 2.2: https://github.com/OpenSlides/OpenSlides/milestones/2.2

For more details and technical information about this release please take a look at the [CHANGELOG](https://github.com/OpenSlides/OpenSlides/blob/master/CHANGELOG).