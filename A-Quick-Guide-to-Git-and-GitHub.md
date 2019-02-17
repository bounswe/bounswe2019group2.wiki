## What is Git?
“Git is a free and open source distributed version control system.” as stated in their own website. It is a complicated definition so let’s do some explaining. The free and open source part is easy. It is free to download and you can access the source code here: https://github.com/git/git. There are more than 1200 contributors currently.
 
A version control system is basically a system where you have access to <b>every</b> version of your code. This is particularly important since as you make changes in your code you may have to deal with some bugs that occur because of your changes. If they become unfixable you may have to return to the previous version and with Git this is really simple.

What about the significance of <b>distributed</b>? Well unlike a centralized version control system where people can only make changes in the master branch, in a distributed system contributors of the project will pull the current version of the program and make changes locally and then push the project back to a remote branch to test the updates and check if they are bug-free. And this branch will be merged with the master branch only if it is proven to work. This way the current project will not be affected by a buggy code piece pushed by a contributor and everyone can work on the latest stable version of the code which saves time.

Then we come to another question:

## What is GitHub?

The project which is being managed by Git needs to be hosted on a server or computer and Github is solving this problem. So basically GitHub is a Git repository hosting service.

The issue feature in GitHub is useful for making people aware of detected bugs, proposing some improvements or just discussions. When the code is being updated, the coders can open a branch and do the changes there without affecting the original code. Then when the update is done you can open a pull request to show the changes you did to your team members and discuss them. If everyone is happy with the new version you can merge the pull request and this way your code will run smoothly without any disturbance while updating.

These are what makes Git and GitHub popular among coders.

## How to start with Git? 

Before you start using the Git, you need to install the Git software. Go to this [download page](https://git-scm.com/downloads) and install the right version for your machine. Just follow the instructions, it is like installing any other software. After you install Git successfully, go to your operating system's search bar, write "Git Bash" and start the command line interface. That's all, now you have the Git.

## Most Frequently Used Git Commands

### To Configure User Name and Email
`git config --global user.name "[name]"` <br>
_Sets the name you want to be attached to your commit transactions_

`git config --global user.email "[email address]"` <br>
_Sets the email you want to be attached to your commit transactions_

### To Create Repositories
`git init [project-name]`<br>
_Creates a new local repository with the specified name_

`git clone [url]` <br>
_Downloads a project and its entire version history_

### To Make Changes
`git status` <br>
_Lists all new or modified files to be committed_

`git diff` <br>
_Shows file differences not yet staged_

`git add [file]` <br>
_Snapshots the file in preparation for versioning_

`git commit -m "[descriptive message]"` <br>
_Records file snapshots permanently in version history_

### To Group Changes
`git branch` <br>
_Lists all local branches in the current repository_

`git branch [branch-name]` <br>
_Creates a new branch_

`git checkout [branch-name]` <br>
_Switches to the specified branch and updates the working directory_

`git merge [branch]` <br>
_Combines the specified branch's history into the current branch_

`git branch -d [branch-name]` <br>
_Deletes the specified branch_

### To Review History
`git log` <br>
_Lists version history for the current branch_

`git diff [first-branch]...[second-branch]` <br>
_Shows content differences between two branches_

`git show [commit]` <br>
_Outputs metadata and content changes of the specified commit_

### To Synchronize Changes
`git fetch [bookmark]` <br>
_Downloads all history from the repository bookmark_

`git merge [bookmark]/[branch]` <br>
_Combines bookmark's branch into current local branch_

`git push [alias] [branch]` <br>
_Uploads all local branch commits to GitHub_

`git pull` <br>
_Downloads bookmark history and incorporates changes_

### To Redo Commits
`git reset [commit]` <br>
_Undoes all commits after [commit], preserving changes locally_

`git reset --hard [commit]` <br>
_Discards all history and changes back to the specified amount_

\* This commands and explanations are taken from the official [Git Cheat Sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf). 

### Resources:

* https://medium.com/launch-school/understanding-git-and-github-8ac987877a5
* https://www.youtube.com/watch?v=w3jLJU7DT5E
* https://git-scm.com
* https://youtu.be/1ffBJ4sVUb4
* https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf



