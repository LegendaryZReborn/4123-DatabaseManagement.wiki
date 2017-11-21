#The (Hopefully) easy guide to basic Git use
___

This guide is going to make a few assumptions. For now I'm assuming that you've already made your own fork of the repository and that you're pushing your changes to that fork. I'm also assuming that you aren't using branches (shame on you, but not really). If this isn't the case and you want me to specify more instructions for you let me know.
___
First some Definitions:
###Fork
A fork is an exact copy of a repository (at least at the moment you made the fork). Making a fork for yourself allows you to change the contents of the repository without harming anything in the original repository.

###Upstream
Upstream refers to the branch that your fork is pulling contents from.
Branch, A version of the original repository. Somewhat like a fork, but changes made on one branch will not be reflected in any other branch. I say a version because branches are an easy way to do version control, if you want to play around with the project but may need to revert completely, making a branch would be a way to do that.

**So lets begin** 
1. `git pull`
Always do this before you begin working on the project. on any file. it'll hurt less in the long run to start your work as up to date as possible. 

2. `git add <name of file/s you edited>`
Do this when you're done with your work and ready to commit it.
Try not to use the git add * or git add . commands. In you changed any other file, say by opening it to check variable names(even if you didn't actually make a change but it thinks you did) your going to save it as well. now you're treading into someone else territory and they may have to fix your alteration to their code.

3. `git commit - m "<your commit message>"`
Commit messages should always be descriptive. Not a paragraph long descriptive but verbose enough to direct someone exactly where to go if they want to see your changes themselves. Just saying 'Updated DAO.java' isn't helpful. 'Updated getNextEnvNumber() in DAO.java with faster logic/more descriptive variable names' is much better. Once they've found the changes in your code then having detailed and descriptive comments will take care of the rest. **COMMENT YOUR CODE!!!**

4. `git push`
Finally we've reached the last step. At this point the changes have been saved in your local branch but not in the repository that you forked. Because you already pulled changes to your fork, (_right?_) you can push to your fork now with no worries. There, you're done.