h1. Using Git with PortAudio

There are brief instructions for using Git. Git is extremely powerful so it is worth learning more about Git.

* [[url:https://www.atlassian.com/git/tutorials/|Atlassion Git Tutorial]]
* [[url:https://try.github.io/levels/1/challenges/1|Interactive Git Tutorial on GitHub]]

h2. Checking Out the Git Repo

Visit [[url:https://www.assembla.com/spaces/portaudio/git/source|this page]] to get the URL for cloning the repo. For example, to clone using HTTP:

<pre><code>git clone  https://git.assembla.com/portaudio.git
</code></pre>

h2. Making a Change

Before making a change, you should start a new branch. For example, to start a branch named "testchannels", enter:

<pre><code>cd portaudio
git checkout -b testchannels
</code></pre>

Make changes to the code. Now to see what is changed enter:

<pre><code>git status
git diff
</code></pre>

You can stage these changes and make them ready to be committed. You can either add individual files by filename or by folder. Or add everything:

<pre><code>git add .
</code></pre>

Now commit the changes to your local repository.

<pre><code>git commit
git diff HEAD^
</code></pre>

You will be asked to enter a change log. Please put a summary on the first line. Then leave a blank line. Then add more text.

Now you can push your "testlatency" branch to Assembla.

<pre><code>git push origin testlatency
</code></pre>

Now go to Assembla and create a Merge Request for your branch into master.


