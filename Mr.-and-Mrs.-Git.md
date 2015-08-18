This Monty Python episode explains what a _git_ is:

https://www.youtube.com/watch?v=HtyO4tmpPdk

<em>Git</em> is British slang for a boorish, unpleasant person with poor social skills. When Linus Torvalds created a version control system in 2005, he called it "the information manager from hell," and named it Git.

GitHub was started in 2007 and launched in 2008. GitHub is the opposite of a git; its slogan is "Social Coding." The idea was to use Git to make open-source projects more like Facebook or Twitter.

Git can be run from the terminal or using the GitHub desktop app, or using many other desktop apps.

<h2>Basic Concepts</h2>

Git can be used <em>locally</em> or <em>remotely</em>. Used locally, Git maintains a <em>branch</em> of previous versions of your files, in case you need to go back to an old version. Time Machine also saves your files, but Git includes comments identifying each revision, and has features for branching so that other coders can collaborate on your project.

Used remotely with GitHub, your files are safely stored in "the cloud." Also, strangers can download your code and collaborate on your project.

When you copy someone else's GitHub repository to your GitHub account, this is called <em>forking</em>. When you download the forked repository

While you likely have only one GitHub account, you can have many repositories. If you want to use Git remotely, start by setting a GitHub account (free). Then install Git on your computer.

Git begins with initializing a local repository. This will track all the files in its directory and subdirectory.

Git has four types of stages of files:

<ol>
	<li><em>Unstaged</em> or untracked files that you're working on, as well as files or subdirectories you've added to the directory.</li>
	<li>You then <em>add</em> the files you want tracked to the <em>staging area</em>.</li>
	<li>When you're ready to save files, you <em>commit</em> the files from the staging area to Git.</li>
	<li>When you're ready to upload the files to "the cloud," you <em>push</em> the files to GitHub.</li>
</ol>

Here's a video explaining this:

https://www.youtube.com/watch?v=1ffBJ4sVUb4

Two books about Git:
<ul>
	<li><a href="http://git-scm.com/book/en/v2">Pro Git</a></li>
	<li><a href="http://shop.oreilly.com/product/0636920022862.do">Version Control with Git</a></li>
</ul>

<h2>Using Git From the Terminal</h2>

To initiate a git repository in your current directory:

<strong>git init</strong>

At Galvanize we installed something in our terminal that changes the prompt to show the git status. (I don't remember how we did this.) My terminal prompt changes to 

<strong>my_directory git:(master)</strong>

<em>git:()</em> is in purple and <em>master</em> is in red.

To check the status of your files:

<strong>git status</strong>

This will tell you what branch you're on (usually the master branch), then under "Changes to be committed:" you'll see your staged files in green, then under "Untracked files:" you'll see your unstaged files in red.

When I create a file, a yellow x appears in the prompt. I'm not sure what the yellow x indicates.

To add the unstaged file <em>git.txt</em> to the staging area:

<strong>git add git.txt</strong>

or

<strong>git add -A</strong>

or 

<strong>git add *</strong>

to add all the files in the directory.

Then run <strong>git status</strong> again to see if your files are staged (green).

To save your staged files:

<strong>git commit -m "Fixed bug that was bugging me."</strong>

Is the author's name automatically added to the comment?

You can use <strong>setenv</strong> or <strong>export</strong> to make Git open your favorite text editor so you can write a long, clear comment.

Run <strong>git status</strong> again and you should see

<strong>On branch master
nothing to commit, working directory clean</strong>

To upload your files to GitHub, you can connect to GitHub via HTTPS or SSH. HTTPS is a pain because it asks for your username and password every time you upload files. SSH is easier because it gives you a URL to include in your command, and no password is required. You will need to set up SSH and create an SSH passphrase. Then when you create a remote repository in GitHub (the + button to the right of your name in the upper right part of the GitHub screen)

<a href="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-1.59.02-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-1.59.02-PM.png" alt="Screen Shot 2015-04-26 at 1.59.02 PM" width="134" height="48" class="aligncenter size-full wp-image-1703" /></a>

look down the right column of your new GitHub repository and you'll see the SSH clone URL:

<a href="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-1.59.23-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-1.59.23-PM.png" alt="Screen Shot 2015-04-26 at 1.59.23 PM" width="185" height="97" class="aligncenter size-full wp-image-1704" /></a>

Click the clipboard icon to the right of the SSH clone URL to copy it to your clipboard. Now go back to your terminal and enter:

<strong>git remote add origin git@github.com:tdkehoe/my_repository.git</strong>

"Origin" can be any name you want. "Origin" is the standard name for the first or canonical repository. If you've forked someone else's project, you might want to choose another name.

As noted above, git@github.com:... is copied from your SSH clone URL.

Lastly,

<strong>git push origin master</strong>

You can then look at your GitHub repository and you should see your files.

<em>Master</em> is the latest commit. I'm not sure what <em>HEAD</em> refers to.

<h2>Pushing To an Existing Repository</h2>

To see what remote repository a directory is connected to:

<strong>git remote -v</strong>

If no remote repository is connected, then add a remote repository:

<strong>git remote add origin git@github.com:tdkehoe/my_repository.git</strong>

When your local repository is connected to your remote repository, this command uploads your files:

<strong>git push origin master</strong>

That command uploads your files to your master branch, which works great if you have only one branch in your remote repository. If you have more than one branch, add <strong>-u</strong>:

git push -u origin my_preferred_branch

If you make a mistake, you can remove the remote origin:

<strong>git remote rm origin</strong>

If that doesn't work you can remove the .git file from the directory. This will delete your version history so only do this if you just made the mistake.

<h2>Downloading From GitHub</h2>

To see what remote repository a directory is connected to:

<strong>git remote -v</strong>

To download a repository:

<strong>git pull origin master git@github.com:tdkehoe/my_repository.git</strong>

Why does <em>git remote -v</em> tell you to <em>fetch</em> instead of <em>pull</em>?

<h2>Forking Someone's Else's GitHub Repository</h2>

In GitHub, find the user you're looking for, then find the repository you want to work on. In the upper right you'll see a button to fork the repository:

<a href="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-2.22.07-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-2.22.07-PM.png" alt="Screen Shot 2015-04-26 at 2.22.07 PM" width="389" height="58" class="aligncenter size-full wp-image-1713" /></a>

Now you should have a new repository in your GitHub account. Copy the SSH clone URL to your clipboard, and enter the <strong>git clone</strong> command:

<strong>git clone git@github.com:tdkehoe/their_repository.git</strong>

You don't need to make a directory for the repository, git will do this for you.

After you've cloned the repository, you can then download more stuff with <strong>git pull</strong>:

<strong>git pull origin master git@github.com:tdkehoe/their_repository.git</strong>

Now you should have a local repository (on your computer).

To send your changes to the origin (the original owner), make a <em>pull request</em>. Pull requests are not part of Git, they are unique to GitHub. (Anything involving social skills is GitHub, not Git.)

Pull requests are the green button on the left, in your repository (not in the other person's directory).

<a href="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-2.19.56-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-2.19.56-PM.png" alt="Screen Shot 2015-04-26 at 2.19.56 PM" width="336" height="58" class="aligncenter size-full wp-image-1711" /></a>

Add a comment explaining your changes.

<h2>Deleting Repositories</h2>

There's no command to delete a local repository. Instead, go to the root-directory of your repository and enter

<strong>rm .git</strong>

You could use <strong>ls -a</strong> to show the hidden files.

To delete a remote directory, go to the repository's page in GitHub and look for <em>Settings</em> at the bottom of the right column:

<a href="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-3.31.43-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-3.31.43-PM.png" alt="Screen Shot 2015-04-26 at 3.31.43 PM" width="181" height="332" class="aligncenter size-full wp-image-1732" /></a>

In the <em>Settings</em> page, look for the red <em>Danger Zone</em> on the bottom:

<a href="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-3.33.05-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-3.33.05-PM.png" alt="Screen Shot 2015-04-26 at 3.33.05 PM" width="710" height="278" class="aligncenter size-full wp-image-1734" /></a>

Click <em>Delete this repository</em> and follow the instructions.

<h2>Don't Initialize Recursive Repositories</h2>

I wanted to clone a local directory:

<strong>cp -R project/ new_project

cd new_project

git init 

git add -A

git commit -m "Initial commit"

git push origin master ...</strong>

The result on GitHub was this:

<a href="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-3.11.26-PM.png"><img src="https://www.bootchkas.com/wp-content/uploads/2015/04/Screen-Shot-2015-04-26-at-3.11.26-PM.png" alt="Screen Shot 2015-04-26 at 3.11.26 PM" width="786" height="576" class="aligncenter size-full wp-image-1729" /></a>

Note that the folder is grayed out, can't be opened, and shows a folder inside a folder. (The blue folder just shows one folder.) git status showed the directory <em>website</em> twice, once green and listed as a file (not as a directory), and again in red as unstaged. (I couldn't reproduce this to get a screenshot.)

I googled a while and learned that I had an "unreachable submodule," whatever that meant. At that point I gave up and asked Evan, who told me that I had an older repository in the subdirectory <em>website</em>, inside the new repository for my directory <em>project</em>.

<h2>Undoing Stuff</h2>

To unstage a file that has not been committed, or has been committed but not uploaded:

<strong>git reset HEAD file.name</strong>

To revert to the last saved version of your file:

```git checkout -- file.name```

Be careful with <strong>checkout</strong>, it can't be undone.

<hr>

That's a basic of Git and GitHub. More stuff later...

And then there's <em>Repo Man</em>:

https://www.youtube.com/watch?v=DLGrXGEMOSo

#Branching and Merging

To create a new local branch:

    git branch dolphins

To move to the new branch:

    git checkout dolphins

To move back to the master branch:

    git checkout master

To show all branches:

    glog

or

    glog --all

To upload the new branch to GitHub:

    git push origin dolphins
