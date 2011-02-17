###How To Contribute Code
Whether you've got a bugfix, documentation update, or new feature for us, these are the steps to follow to contribute code back into the main joind.in repo.

**1. Get the latest code from Github**

You'll need to understand a little bit about how git and gihub work before this step (if you need an introduction guide, Github [[has a good one|http://learn.github.com/p/intro.html]] you can learn from). In simple terms, log in to github, visit the joind.in project page, and click the "fork" button to create your own copy of the repo.  You will push your changes to this new repo under your own github account, and we will pull changes into the main repo from there.

For the sake of the rest of the examples in this guide, we're going to assume your Github username is "**arthurdent**" and use that in our examples.

Now, we want to grab the latest from this newly created repository and pull it down to your local machine. Getting the latest code from your repo is simple, just clone it:

```bash
git clone git://github.com/arthurdent/joind.in.git
cd joind.in
```
This will give you a directory called "joind.in" on your local machine with the latest checkout from your fork of the main Joind.in repo. **Note:** this is *not* a direct reference to the main Joind.in repo. When you make changes in your fork, you'll need to let us know about it so we can pull it over....but that's later in the process.

**2. Add a remote for the main Joind.in repo**

One thing you'll need to do to make things easier to integrate and keep up to date in your fork is to add the main Joind.in repo as a remote reference. This way you can fetch the latest code from the production version and integrate it. So, here's how to set that up:

```bash
git remote add git://github.com/joindin/joind.in.git joindin-main
git remote   (this will list out your remotes, showing the new one we added)
```

Then, when you need to pull the latest from the main Joind.in repo, you just fetch and merge the master branch:

```bash
git fetch joindin-master
git merge joindin-master/master
```

You can also use *git pull joindin-master master* if you want it all in one step.

**3. Making a branch for your changes**

When adding features or bug fixes, please create a separate branch for each changeset you want us to pull in, either with the issue number in the branch name or with an indication of what the feature is.  For more detailed instructions, read the "Working with Zend Framework" section on [[this page|http://framework.zend.com/wiki/display/ZFDEV2/Zend+Framework+Git+Guide]] - we use the same conventions developed by Zend Framework so we refer to their docs rather than maintaining our own!  To create the branch, do something like this:

```bash
git branch   (lists your current branches)
git branch my_new_code   (makes a new branch called my_new_code)
git branch checkout my_new_code
```

If you're working on an issue in the Issues list for the main Joind.in repo, use the naming convention "joindin-[issue-num]" for your branch name to help us keep track of what your patch actually fixes

**4. Database Patches**

If you need to include a new patch, then create the SQL needed and add it to the next patch number in the /doc/db directory.  You need to include a line that looks like this at the end of your script:

```sql
INSERT INTO patch_history SET patch_number = 17;  
```

The number in that line should match the filename of your new patch number - check out the existing database patches in the project for examples.

**4. Push your code and make a pull request**

When you have finished making your changes, you'll need to push up your changes to your fork so we can grab them. With them all committed, push them:

```bash
git push origin joindin-42
```

This pushes everything in that branch up. Then you can go back over to the main Joind.in github page and issue a pull request from there.  Tell us what you want us to merge and what it does/fixes, and one of us will pick it up.

That lets us know that there's something new from you that needs to be pulled in. We'll review it and get back to you about it if we have any questions. Otherwise, we'll integrate it and let you know when it's in!

**The End***
Hope this guide helps you get started in contributing to the Joind.in project! If you still have questions, don't hesitate to send an email over to info@joind.in and we'll get back to you.  You can also grab us on IRC - we're in #joind.in on freenode