# The (Hopefully) easy guide to basic Git use
___

This guide is going to make a few assumptions. I'm assuming that you aren't using branches (shame on you, but not really). If this isn't the case and you want me to specify more instructions for you let me know.
___
First some Definitions:
### Fork
A fork is an exact copy of a repository (at least at the moment you made the fork). Making a fork for yourself allows you to change the contents of the repository without harming anything in the original repository.

### Upstream
Upstream refers to the branch that your fork is pulling contents from.
Branch, A version of the original repository. Somewhat like a fork, but changes made on one branch will not be reflected in any other branch. I say a version because branches are an easy way to do version control, if you want to play around with the project but may need to revert completely, making a branch would be a way to do that.

## Super basic git interaction
 
1. `git pull`
Always do this before you begin working on the project. On any file. It'll hurt less in the long run to start your work as up to date as possible. 

2. `git add <name of file/s you edited>`
Do this when you're done with your work and ready to commit it.
Try not to use the git add * or git add . commands. If you changed any other file, say by opening it to check variable names(even if you didn't actually make a change but it thinks you did) you're going to save it as well. Now you're treading into someone else territory and they may have to fix your alteration to their code.

3. `git commit - m "<your commit message>"`
Commit messages should always be descriptive. Not a paragraph long descriptive but verbose enough to direct someone exactly where to go if they want to see your changes themselves. Just saying 'Updated DAO.java' isn't helpful. 'Updated getNextEnvNumber() in DAO.java with faster logic/more descriptive variable names' is much better. Once they've found the changes in your code then having detailed and descriptive comments will take care of the rest. **COMMENT YOUR CODE!!!**

4. `git push`
Finally we've reached the last step. At this point the changes have been saved in your local branch but not in the repository that you forked. Because you already pulled changes to your fork, (_right?_) you can push to your fork now with no worries. There, you're done.

## Forks, what are they, when to use them, how to use them 
A **_fork_** is simply an exact copy of the repository that it forked _from_ at the moment you choose to make the fork. So all the files, the history of the files, the contribution statistics, everything is copied to your new fork.
The most common use of a fork is the way you'll be using it, to propose your changes to a project that is owned by another person. This allows the repo owner to maintain some control over what comes into the project, but allows you all the tools you need to test the project yourself.

**So let's make a fork**
1. On GitHub find the page for the repo you want to fork. Near the top of the page (under the dark header bar) there is a button that says "**Fork**". Push it. Do it. It should make your fork on its own, if not then GitHub provides a link for troubleshooting.

2. Now you have your copy of the original repo on your GitHub profile, and we're going to clone this repo. So navigate to your copy of the repo and locate the "**Clone or download**" button. Clicking that button opens a small dropdown where you can copy the HTTPS of your repo, and thats what you want.

3. Open a Git Bash terminal and navigate to the folder that you want your clone of the repo to live in. Once there type `git clone https://github.com/<your username>/<you repo name>.git` That url is just the one that you copied from your forked repo page. This will start making a copy of your fork on your local machine.

4. Now we're going to add a **_remote_**. The remote will be how we keep your local files up-to-date with the original repo. `git remote add <name of the remote> https://github.com/<original owner username>/<original owner repo name>.git` That url can be found the same way you found the one to clone your repo, except this one is on the original repo page. The name that you give your remote doesn't really matter but it's good practice to name it indicativly, so **Origin** or **Upstream** would be good names.

5. You are now the proud owner of a fully functioning fork! Congratulations! Use the basic commands detailed in the start of this guide to interact with your fork.

