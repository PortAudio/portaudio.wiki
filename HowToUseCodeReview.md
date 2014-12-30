
This page is only for PortAudio developers who have write permission to the SVN repository.

h1. How to Use Assembla Code Review for PortAudio

If you want to make a change to PortAudio then please do your work in an SVN branch, request a code review, then merge your code back into the main trunk. 

h2. Creating a Branch

For efficiency sake, create the branch in the SVN repository then checkout a working copy of your branch. This will create a copy of the trunk that is mostly just softlinks on the server.

First find a name that has not already been taken. You can see a list of [[url:https://www.assembla.com/code/portaudio/subversion/nodes/1934/portaudio/branches|existing branches here.]] Look in "portaudio/branches".

I suggest putting your initials in the branch name to avoid collisions. (Or should we use personal folders?) Suppose your initials are azx and you want to create a branch called "azx_fix_underflow". Enter:

<pre><code>
cd {workarea}
mkdir azx_fix_underflow
cd azx_fix_underflow

svn copy https://subversion.assembla.com/svn/portaudio/portaudio/trunk \
    https://subversion.assembla.com/svn/portaudio/portaudio/branches/azx_fix_underflow \
   -m "Fix underflow in the thingie."

svn co https://subversion.assembla.com/svn/portaudio/portaudio/branches/versioning .
</code></pre>

To learn more about branching, read the [[url:http://svnbook.red-bean.com/en/1.7/svn.branchmerge.using.html|Red-Bean chapter on Branches.]]

h2. Checking in Changes

TBW

h2. Requesting a Code Review

TBW

h2. Submitting the Final Change

TBW
