This is a page showing all proposed ideas for our application for the [Google Summer of Code 2016](https://summerofcode.withgoogle.com/).

## Prerequisites
* Be a student enrolled at a university
* Solid understanding of JavaScript/HTML and/or Python

## Contribution Guidelines
1. Join the OpenSlides [users-de](http://mail.openslides.org/listinfo/users-de/) or [users-en](http://mail.openslides.org/listinfo/users-en/) mailinglist.
1. Fork OpenSlides repository, checkout current master branch and follow the development installation instructions in [README](https://github.com/OpenSlides/OpenSlides#v-development) to run OpenSlides server.
1. Contribute your code as pull request.
1. If you have questions ask on the mailinglist, or in IRC (#openslides / #openslides.de on irc.freenode.net)!

We are happy about every code contribution and appreciate your effort to help us developing OpenSlides!

## Google Summer of Code Registration Procedure
1. Lookout for interesting ideas on this page and choose multiple according to the time you expect to work on them. You can also propose your own ideas.
1. Tell us about your plans on the mailinglist.
1. Apply officially on the [Google Summer of Code page](https://summerofcode.withgoogle.com/) (Registration opens on March 14th 2016)

## Ideas

This is a list of larger tasks which we have on our roadmap, and which we feel are well suited for GSoC projects.

### Multi projector support
Currently with 2.0 OpenSlides supports only one projector. Aim it to allow multiple projectors which a stuff member can manager in the web interface (e.g. 1st projector for agenda, 2nd for list of speakers, 3rd for motions/elections/misc). To project an item the manager can choice which projector should show it.

See [#930](https://github.com/OpenSlides/OpenSlides/issues/930)

### Replace reportlab by jsPDF
see [#1640](https://github.com/OpenSlides/OpenSlides/issues/1640)

### Electronic voting with OpenSlides
Implement electronic voting feature for motions and elections in OpenSlides. It should be allows delegates to vote directly in OpenSlides "Yes/No/Abstain" for a motion or a candidate in an election. (Should be implemented as plugin to deactivate it easyly.)

The current OpenSlides plugin ["VoteCollector"](https://github.com/OpenSlides/openslides-votecollector) requires extra voting keypad hardware. So it's not suitable for a virtual assembly.

### OpenID support
Allow users to login to OpenSlides by OpenID.

### Use WebRT video slides
see [#221](https://github.com/OpenSlides/OpenSlides/issues/221)

### ??? (your idea!)