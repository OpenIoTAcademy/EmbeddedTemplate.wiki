GIT is an advanced versioning tool and provides many advanced features to simplify version management.

*Open IoT Academy* developers are free to use all GIT features, but Open IoT Academy recommends following instructions to manage the code versioning and contribute on Open IoT Academy. It also simplifies the integration of newbies.

**1. Get Open IoT Academy Code Base (Repository)**

Use *git clone* command to clone Open IOT Academy repository from remote to your local.

> git clone https://github.com/OpenIoTAcademy/<REPO_NAME>.git

When you clone a git repository, a _local master_ branch is created and tracks _remote master_ branch.

Now, go to the directory and start to use the repository.

For the first time, you may need to set your name and e-mail for the repository which will be shown as author details. 
> git config user.email "you@example.com"

> git config user.name "Your Name"

**2. Create a new branch.**

When you need to modify Open IoT Academy code base, please create a new branch. Open IoT Academy recommends a new branch from the latest master branch which has the latest modifications; please check out the master branch first,

> git checkout master

And rebase your local master with the remote master to get latest commits from the remote master.

> git pull --rebase origin master

Now create a new branch from the local master branch. Please use *git checkout* command with -b parameters to create a new branch.

> git checkout -b <NEW_BRANCH_NAME>

**IMPORTANT - Branch Name Convention:** Commits and tickets (GitHub Issues) in the repository should be mapped to trace the commits easily. So, when creating a new branch, please use the following notation.

> T-{IssueNo}

Example; if create a branch for *Issue 56* in GitHub Issues page, branch name must be T-56)

Once the new branch is created, you can start to work in the new branch.

**3. Committing Changes**

Once the modifications have done or want to save intermediate changes in the local branch, commit the modifications. Use *git commit* command with -am parameters to commit your changes (-a: git add -m: message)

> git commit -am "T-{IssueNo} : The Commit Message"

or if you would like to commit only some of the modified files, instead of all modified files, specify to be committed files and commit using -m flag. 

> git commit {Files/Folders to commit} -m "T-{IssueNo} : The Commit Message"

**IMP - Commit Message Convention:** Commits and tickets (GitHub Issues) in the repository should be mapped to trace commits easily. So, when committing a new change, please use the following notation.

> "T-{TicketNo} : {Your Commit Message}"

Example; if the branch name is T-56 and your commit message is “Feature XXX is implemented”, then the comment message should be like following

> git commit -am "T-56 : Feature XXX is implemented "

**3.1 Squash Commits (Merge multiple commits into a single commit):** You may want to commit your changes for intermediate steps like step1, step2 as a backup during the development and once all effort is done, please merge all of your intermediate commits into a single commit before pushing to the remote; *Open IoT Academy* especially expects a clean and straightforward git history.

Example

> git commit -am "T-999 : Initial implementation for Ticket 999"

> git commit -am "T-999 : Comments are added"

> git commit -am "T-999 : Unittest are implemented"

In the above case, you will have tree intermediate commits, please merge them into a single commit using *git rebase -i* (i: interactive) command.

> git rebase -i HEAD~{Num of commits to be merged}

In the above example, there are three commits so the command should be

> git rebase -i HEAD~3

When you call this command, git opens a window.

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/GitSquash1.png)

In that window, you will see your commits. In that editor, type 'i' to switch to “edit” mode. Do not change the first item, but replace 'pick' expressions with 'squash' or ‘s’ of all other commits. See the following picture

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/GitSquash2.png)

When you finish, press 'ESC' to enter command mode and type ':', 'w' and 'q' to save(w) your changes and quit (q). GIT rebases your changes and opens another window to modify your commit messages.

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/GitSquash3.png)

In that window, you can change your commit messages. You can delete messages except first one, and you can write a clear explanation in the commit message.

![](https://github.com/OpenIoTAcademy/Resources/blob/master/Images/GitSquash4.png)

Once you have done your modification, you can type 'ESC', ':', 'w' and 'q' to save and exit to complete squash.

Your commits are merged into a single commit.

**4. Push Your Local Changes to Remote**

Once all modifications are done, please push local changes to remote using *git push* command, but before that, you need to be sure whether if your local branch is still up-to-date by remote. It is because while you are developing your code, other commits might be merged to master branch and new commits may conflict with yours. 

All conflict must be solved in the local before pushing the remote. 

To solve that, please fetch all commits from the remote master; just rebase your local branch with remote master.

> git pull --rebase origin master

In that case, you may have conflicts, so please solve conflicts first; please use "git mergetool" to resolve the conflicts). After conflicts are resolved,  please push your code to remote.

> git push origin {LOCAL_BRANCH_NAME}:{REMOTE_BRANCH_NAME}

**IMP **: Please select same names for local and remote branches.

Example, if the branch name is T-56, use 

> git push origin T-56 : T-56

Now, your changes are in the remote, and you can create a Pull Request in GithHub UI from your remote branch to the master branch.

**5. Fixing Code Review Bugs and Comments.**

Open IOT Academy uses built-in Github code review tool to review code modifications in the pull request. The developer has to fix code review bugs and comments. Once the developer is fixed the issues,

- a. Commits modifications first in the local branch (Section 3)
- b. Push commits to the remote branch. 
  **[IMP]** Please do not squash commits until code review is completed. Just push new commits otherwise code review tools maynot differentiate modifications in squashed commits and does not update the code review.
- c. Once fixes pushed to remote, Pull Requests will be updated automatically. If reviewers do not accept the changes or they have added new bugs/comments, the developer must repeat the steps until the review is completed accepted.

**Final**

If the repository master, accepts the changes and your changes pass all tests, the repo master merges the commit into the master branch and deletes your remote branch.

Until Code Review completed, you may need to push several commits about fixes, but buggy commits and intermediate commits to fix the issues should not appear in the stable mainline (master branch).

Herein, the repository master uses Squash option while merging the accepted pull request.

 