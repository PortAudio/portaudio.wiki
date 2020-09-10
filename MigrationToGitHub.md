!<http://www.portaudio.com/images/portaudio_logo.png!

h1. Plan for Migrating Repository, Tickets, Wiki to GitHub

h2. Resources and Links

* PortAudio Organization on GitHub [[url:https://github.com/PortAudio|https://github.com/PortAudio]]
* [[url:https://github.com/orgs/PortAudio/projects/1|Project Tracking for this Migration]]
* [[url:https://lists.columbia.edu/pipermail/portaudio/2019-September/001918.html|Email thread from September 2019]]
* [[url:https://lists.columbia.edu/pipermail/portaudio/2020-July/002148.html|Email thread from July 2020]]
* [[url:https://www.codeproject.com/Articles/5247083/Migrating-from-Assembla-to-Github-using-Automation|Migrating from Assembla to GitHub]]
* [[url:https://github.com/sveinse/assembla2github-portaudio|SVein's Wiki Migration script]]
* [[url:http://www.rossbencina.com/static/portaudio/assembla-backup-20200731/|Ross page of backups from Assembla]]

h2. Original High Level Plan by Ross Bencina from September 2019 email

# Merge or discard open merge requests
# Archive all repos and content currently on Assembla
# Work out which new host to use [decided: GitHub]
# Port the git repo
# Port the wiki
# Port/rehost open tickets to new platform, and/or host closed tickets somewhere in static form. For example, this could take the form of a re-skinned static screen-scrape hosted at portaudio.com.
# Put Assembla site into some kind of reduced/stub state.

h2. How to Port Repository

GitHub provides a [[url:https://docs.github.com/en/github/importing-your-projects-to-github/importing-source-code-to-github|GitHub Importer]] that can also match and modify authors.

# Visit [[url:https://github.com/portaudio|https://github.com/portaudio]]
# Click "Create a new repository"
# Click"Import a repository"
# Enter "https://git.assembla.com/portaudio.git" as the old clone URL
# Enter a name="test-migration-1" and click "Begin Import"
# Waited two minutes and got:  [[url:https://github.com/philburk/test-migration-1|https://github.com/philburk/test-migration-1]]

The new repo has 12 release tags. The 35 branches were preserved so it would be easy to finish the pending merge requests. Compare these
* [[url:https://github.com/philburk/test-migration-1/compare/unixmutex|diff on GitHub]]
* [[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/4022683?section=files|Merge Request on Assembla]]

Ownership for RossBencina, philburk, dmitrykos, dechamps, nickappleton were associated with GitHub accounts by matching emails. One commit from DaShun to add ASIO lib on April 16, 2018 was not matched.  Commits before April 10, 2016 have names but they are not matched. That is when we switched from SVN to Git. They probably cannot be matched but at least the original names are on the commits. There are no unmatched commits after April 10, 2016.

.h3 How to Map Old Names from SVN

This hack allows GitHub to match old names before 2016.  The email addresses from SVN are stored with a hash for the domain. Everyone has the same hash. For example:
* rbencina@0f58301d-fd10-0410-b4af-bbb618454e57
* philburk@0f58301d-fd10-0410-b4af-bbb618454e57

By adding that email address to your GitHub profile, GitHub will match those commits to your account.
The email address cannot be verified because it is not real. I don't know if that will cause problems.

OR, here are manual steps provided by Svein Seldal

<pre><code>git clone --mirror git@git.assembla.com:portaudio.git
cd portaudio.git
git remote add github git@github.com:${user}/${repo}.git
git push github --all
git push github --tags
</code></pre>

Demo of this procedure at [[url:https://github.com/sveinse/sandbox4|https://github.com/sveinse/sandbox4]]

h2. How to Port Wiki and Tickets

Use the version of assembla2github extended for PortAudio by Svein Seldal. Full instructions are here: [[url:https://github.com/sveinse/assembla2github-portaudio#procedure|https://github.com/sveinse/assembla2github-portaudio#procedure|]]


h2. Goals, Priorities and Requirements

Goals: 
* Lose as little data as possible.
* Automate as much as possible
* Do one or more draft migrations to test/verify
* No manual edits until after the final automated migration

h3. Git Import

Strong Desire: 
* transfer/translate user names on commits. use GitHub Importer to assign email/user names. Will need each committer’s GitHub user name [GitHub importer will map users with same email address automatically, otherwise: if commits have email addresses, github will match them later if user adds that email address to their account. If we have GitHub user names, can do matching during import. Phil is going to try to make a list of user names that we need based on a test import.]
    

h3. Project Commiters/Collaborators

* Committers/Collaborators [deal with manually after automated migration]

h3. Merge Requests

Phil and Ross have reviewed the open merge requests and merged the few that made sense to merge now. The rest of the merge requests will be left open and ported across manually once the GitHub migration is complete.

h3. Wiki

Minimum requirements:

* all wiki pages [current revision] migrated
* all images on wiki pages migrated

Extra:

* older page revisions


h3. Tickets

Minimum requirements:

* Ticket numbers: Retain ticket numbers -- needed because existing tickets and commit messages reference ticket numbers with # notation. See "Note" below about #223.
* Don’t need assembla ticket numbers in ticket name e.g. "[#123]" at start of name if we can get github ticket numbers to line up.
* Assignee
* Attachments
* Milestones [DONE?]
* Status {New, Open, Closed, etc.} [DONE?]
* Include commenter name in ticket comments somehow [e.g. next to date]
* Retain ticket fields {Priority, Component, Keywords, Tags}, ideally as labels: https://docs.github.com/en/github/managing-your-work-on-github/applying-labels-to-issues-and-pull-requests

Note: [August 8: seems to be an issue with git ticket numbers being out of sync with our ticket numbers e.g. https://github.com/illuusio/test_portaudio_export/issues/288 is Assembla ticket #289 -- got out of sync on/after number 223.
It may be because Ticket #223 is broken in Assembla, or it may be a list instead of a real ticket. So it gets skipped. Assembla Ticket #224 is then assigned index #223 GitHub.
We can probably fix this be putting in a dummy Ticket in the Ticket dump file. Compare these two links.

* [[url:https://app.assembla.com/spaces/portaudio/tickets/realtime_list?ticket=222|good ticket 222]]
* [[url:https://app.assembla.com/spaces/portaudio/tickets/realtime_list?ticket=223|bad ticket 223]]
* [[url:https://app.assembla.com/spaces/portaudio/tickets/realtime_list?ticket=224|good ticket 224]]

Important:
* Create tickets either with original user name or special "PortAudio GitHub Import" user that we create
* Event Dates [especially creation date/close date]

Nice to have:
* Remove first "[#123] -" from ticket name
* Fix milestone names e.g. "[#951063] - V19-M3" --> "V19-M3"
