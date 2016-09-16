h1. Using Git with PortAudio

This page has brief instructions for using Git. Git is extremely powerful so it is worth learning more about Git. Here are some links to more information.

* [[url:https://www.atlassian.com/git/tutorials/|Atlassion Git Tutorial]]
* [[url:https://try.github.io/levels/1/challenges/1|Interactive Git Tutorial on GitHub]]
* [[url:http://gitref.org/index.html|Git Reference]]

h2. Checking Out the Git Repo

Visit [[url:https://www.assembla.com/spaces/portaudio/git/source|this page]] to get the URL for cloning the repo. For example, to clone using HTTP:

<pre><code>git clone  https://git.assembla.com/portaudio.git
</code></pre>

h2. Making a Change

Before making a change, you should start a new branch. You should never work in the master branch. If you are working on fixing a ticketed bug, eg. #123,  you could name the branch ticket_123. To start a branch named "ticket_123", enter:

<pre><code>cd portaudio
git checkout -b ticket_123
</code></pre>

You can see a list of current branches:

<pre><code>git branch
</code></pre>

Make changes to the code using your favorite text editor or IDE. Then to see what is changed enter:

<pre><code>git status
git diff
</code></pre>

You can stage these changes and make them ready to be committed. You can either add individual files by filename or by folder. Or add everything under the current directory using a dot:

<pre><code>git add .
git status
</code></pre>

Now commit the changes to your local repository.

<pre><code>git commit
git diff HEAD^
</code></pre>

You will be asked to enter a change log. Please put a summary on the first line. Then leave a blank line. Then add more text.

Now you can push your "ticket_123" branch to Assembla.

<pre><code>git push origin ticket_123
</code></pre>

h2. Creating a Merge Request

Now go to Assembla and create a Merge Request for your branch into master. On this page:

[[url:https://www.assembla.com/spaces/portaudio/git/source]]

click on a "New Merge Request" near the top right of the page.
Then select your branch, eg. "ticket_123" as the "From" branch and "master as the "To" branch.
You will see a button appear to "Create a Merge Request".

After creating a Merge Request, please ask for a code review. You can send an email to the PortAudio mail list along with a link
to the Merge Request.

h2. Modifying a Merge Request

If your request is approved then you can merge it. But you may need to make a change to Merge Request. Go back to the same branch:

<pre><code>git checkout ticket_123
</code></pre>

Edit the files as needed. Then add and make a new commit. (Do not amend the old commit.)

<pre><code>git status
git add .
git commit
git push origin ticket_123
</code></pre>

Your latest change will be a new "changeset" or "version" in the same Merge Request.

h2. Submitting the Merge Request

After it has been approved, you can merge your new code by clicking the Merge button in the Merge Request.

h2. Cleaning Up

When you are certain that the merge is complete, you can delete the branch in your local repository:

<pre><code>git branch -D ticket_123
</code></pre>

You can also delete the branch in the main remote repository by pushing an empty source branch. Note the ':' before the important branch name. If you don't feel comfortable doing this then we will periodically delete stale branches.

<pre><code>git push origin :ticket_123
</code></pre>

h2. Commenting on a MergeRequest

Please use the Assembla code review system to critique code instead of the PA mail list.

If you want to leave a comment specific to a line of code then:

# Go to the MergeRequest page.
# Click on the "Files" tab.
# Click on "View Diff" or "Expand all diffs".
# Hover over a line number and notice the little black rectangle that appears.
# Click on the little rectangle.
# An edit box will appear and you can enter a line comment.
# Click "Submit" to save it.

If you want to leave an overall comment then you can do that in the "Activities" tab.
