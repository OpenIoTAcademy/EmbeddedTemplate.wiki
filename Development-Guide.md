You have decided to be part of *Open IoT Academy*?

You need to get Open IoT Academy code base first.

> git clone https://github.com/OpenIoTAcademy/<REPO_NAME>.git

Come on, you can not touch our master branch. Create your own branch

>  git checkout -b {NEW_BRANCH_NAME}

Gosh! You have done your modifications. You are great but let's see is everything ok? Run the unit tests first.

>  make unittest TEST_MODULE={PATH_OF_YOUR_MODULE}

All of your tests passed, great. And how about code coverage of your Unit Tests. Is it less than 100%, please go back home and finish your homework and try again until code coverage reaches 100%.

You are so cool and your module works great. But you need to pass last step, bro. Check all system stability.

> make check_all

Everything is OK and there is no even warning from analysis tools? What the hell is going on? We force this guy but is he still there?

Ok mate, you are the best and send your code us and let's show how code is written by a superhero?

Commit your codes, first.

>  git commit -am "T-{TicketNo} : Your comments for changes"

You can be the best developer ever but still, we are the boss and we have some rules. Your commit comments must start with the following prefix

> T-{TicketNo} ; example if ticket number is 999 your comment must be like that git commit -am "T-999 : Commit Message"  

Everything has not done yet; while you have been developing your code, another superhero might merge their codes to the master branch just before you. You have to get all the changes.

> git pull --rebase origin master

Surprise! You have conflicts. Fix them and try again.

You might commit new things to solve issues but we do not want to see a lot of commits for a ticket; each ticket should have a single commit. Squash all commits into a single commit using *git squash*.
(For details, see [Open IoT Academy Git Tutorial](https://github.com/OpenIoTAcademy/EmbeddedTemplate/wiki/Git-Tutorial) and see section 3.1 and come back once you have done)

You are the Gollum for us which keeps the ring and you have to give ring us to save the middle earth, but we need to validate your ring so put it in a remote branch.

> git push origin {LOCAL_BRANCH}:{REMOTE_BRANCH}

We are sorry, we tricked you, you still have a long way.

Create a Pull Request in GITHUB using "New Pull Request" button in main page. Select your branch in the next window and create a pull request.

In that phase,

- Continuous Integration(CI) tool, runs make check_all command in your pull request and show results in your pull request. Luck guy, CI does everything for you. But you have to see following nice picture in your pull request.

![img](https://camo.githubusercontent.com/62b4f362064dfe7d567f45a006f2fa2e0eaff0fd/68747470733a2f2f656b38776878652e636c6f7564696d672e696f2f732f63646e2f782f68747470733a2f2f7777772e676974626f6f6b2e636f6d2f636f6e74656e742f626f6f6b2f702d6f732f702d6f732f7472617669732d6769742e706e673f763d31352e312e30)

You have passed our server tests and still alive but it is just a computer, man.

Now, it is time to meet Olympus Gods: Code Review. 

When gods add bugs or comments, you have to fix all of them.

- Commit in Local (git commit -am "Comment about code review fixes!")
- Push to remote (git push origin {LOCAL_BRANCH}:{REMOTE_BRANCH})

Do not squash fix commits until code review done.

Good boy, you have done whatever asked. As a gift, Gods closed your code review.

![img](https://camo.githubusercontent.com/82e5a79d430b3fc59d015478e22bb67668612196/68747470733a2f2f656b38776878652e636c6f7564696d672e696f2f732f63646e2f782f68747470733a2f2f7777772e676974626f6f6b2e636f6d2f636f6e74656e742f626f6f6b2f702d6f732f702d6f732f4343436c6f73654c696e6b2e706e673f763d31352e312e30)

Well done. You have successfully completed your task.

You can go home and take a rest now. We will merge your changes into *Open IoT Academy* master branch.

Good job!

------

Are you a lazy guy and is this guide is long to read for you! Do not worry,! Following items are summary of summary for you.


> git clone https://github.com/OpenIoTAcademy/<REPO_NAME>.git

> git checkout -b {NEW_BRANCH_NAME}

> make unittest TEST_MODULE={PATH_OF_YOUR_MODULE}

> make check_all

> git commit -am "T-{TicketNo} : Your comments for changes"

> git pull --rebase origin master

> git push origin {LOCAL_BRANCH}:{REMOTE_BRANCH}

> Create a Pull Request in GITHUB using "New Pull Request" button in the main page. 

> Wait to pass CI Tests

> Fix all Code review issues and close the Code Review. 

> That's all! You are done!
