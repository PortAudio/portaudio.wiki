!<http://www.portaudio.com/images/portaudio_logo.png!

h1. Plan for Migrating Repository, Tickets, Wiki to GitHub

h2. Resources and Links

* PortAudio Organization on GitHub [[url:https://github.com/PortAudio|https://github.com/PortAudio]]
* [[url:https://github.com/orgs/PortAudio/projects/1|Project Tracking for this Migration]]
* [[url:https://lists.columbia.edu/pipermail/portaudio/2019-September/001918.html|Email thread from September 2019]]
* [[url:https://lists.columbia.edu/pipermail/portaudio/2020-July/002148.html|Email thread from July 2020]]
* [[url:https://www.codeproject.com/Articles/5247083/Migrating-from-Assembla-to-Github-using-Automation|Migrating from Assembla to GitHub]]

h2. Original High Level Plan by Ross Bencina from September 2019 email

# Merge or discard open merge requests
# Archive all repos and content currently on Assembla
# Work out which new host to use (I think Phil wants to go with GitHub, 
I'm open to GitHub or GitLab*)
# Port the git repo
# Port the wiki (I think Phil tried this already?)
# Port/rehost open tickets to new platform, and/or host closed tickets somewhere in static form. For example, this could take the form of a re-skinned static screen-scrape hosted at portaudio.com.
# Put Assembla site into some kind of reduced/stub state.

h2. Merge Requests

Phil and Ross have reviewed the open merge requests and merged the few that made sense. The rest of the merge requests will be left open and ported across manually (or automatically) once the GitHub migration is complete.

h2. How to Port Repository

GitHub provides a [[url:https://docs.github.com/en/github/importing-your-projects-to-github/importing-source-code-to-github|GitHub Importer]] that can also match and modify authors.

OR, here are manual steps provided by Svein Seldal

<pre><code>git clone --mirror git@git.assembla.com:portaudio.git
cd portaudio.git
git remote add github git@github.com:${user}/${repo}.git
git push github --all
git push github --tags
</code></pre>

Demo of this procedure at [[url:https://github.com/sveinse/sandbox4|https://github.com/sveinse/sandbox4]]

h2. How to Port Wiki

h2. How to Port Tickets

