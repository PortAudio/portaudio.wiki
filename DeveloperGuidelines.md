# Guide to making life easy for everyone

An important aspect of distributed development is having everyone know what everyone else is doing (or not doing). When people only communicate via email, and often only when something goes wrong (a bug report for example), it's hard to keep track of who is doing what, who is planning to do something, who needs help, and so on. The tools PortAudio developers use offer a number of mechanisms to help with this. The main ones are:


 * [The changesets stream](http://www.assembla.com/code/portaudio/subversion/changesets), which lists all recent SVN commits.
 * [The ticket system](https://github.com/PortAudio/portaudio/issues) for tracking development tasks.
 * [Doxygen generated documentation](http://www.portaudio.com/docs/v19-doxydocs/)
 * [The portaudio mailing list](http://www.portaudio.com/contacts.html) for discussions between developers and users.
 * [The PortAudio wiki](https://github.com/PortAudio/portaudio/wiki)
 * [Change proposals](http://www.portaudio.com/docs/proposals/index.html) - more formalised documents for API changes (most recently used for the V19 API update).


## Use SVN responsibly

 * Follow the [[Rules For SVN Committers|RulesForSvnCommitters]]
 * [[Create branches and use them for code review|HowToUseCodeReview]]


## Write meaningful SVN commit messages

If you write meaningful SVN commit messages other people can see what you're working on.


## Add all future tasks to the ticket system

If you think of a task that needs to be done, but you haven't done it yet, or you want someone else to do it, create a new ticket:
https://github.com/PortAudio/portaudio/issues/new If you don't have Ticket admin priveledges email rossb@audiomulch.com and you'll be given some, it's that simple.


## Crossreferencing SVN commits and issue tickets

You can crossreference a ticket in an SVN commit message simply by including the ticket number with a # before it. You can crossreference an svn changeset in a ticket comment by putting the changeset number between square brackets [ [r:{id}] ]. Keep things crossreferenced whenever you can.


## Post patches to the ticket system

If someone sends you a patch, but you can't/won't action it, at least create a new ticket with the patch attached.
https://github.com/PortAudio/portaudio/issues/new


There are a couple of other things that can be done to help us keep track of where each other is up to (what has been done, what hasn't been done, what we're thinking about doing):


## Don't use doxygen @todo comments

We used to have a guideline to use doxygen @todo tags in the code. Don't do that. If you find things in the code that need doing, please create a ticket.

## Don't forget the style guide

There are PortAudio coding style guidelines, they live here:

[[Implementation Style Guidelines|ImplementationStyleGuidelines]]
