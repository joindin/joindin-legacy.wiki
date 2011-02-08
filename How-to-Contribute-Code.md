###How To Contribute - Code
In this guide, we'll show you the steps you'll need to take to contribute code back to the Joind.in project. These are
just some simple rules to follow to make things run a bit smoother when we integrate your code. So, without further ado...

*Looking for a quick and dirty version? [[Check this out|How to Contribute Code (Quick Guide)]]*

**1. Get the latest code from Github**

You'll need to understand a little bit about how git works before this step (if you need an introduction guide, Github [[has a good one|http://learn.github.com/p/intro.html]] you can learn from). Know the basics already? Awesome - let's get going! Now, you'll want to make your own sandbox to do some of your development in. Github makes this super sumple - just fork it. If you visit the main Joind.in repo page, you just click that handy "Fork" button and you'll have your own repository.

So, for the sake of the rest of the examples in this guide, we're going to assume your Github username is "**arthurdent**". That'll just make referring to your repo easier.

Now, we want to grab the latest from this newly created repository and pull it down to your local machine. Getting the latest code from your is simple, just clone it:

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

Now the fun part - writing code! To make life easier on us, we have one tiny little request - branching is our friend. When you make a branch on your repo, you split out the code and make it so much easier for us to pull in as a while rather than cherry-picking it out. So, lets make a simple branch...

```bash
git branch   (lists your current branches)
git branch my_new_code   (makes a new branch called my_new_code)
git branch checkout my_new_code
```

Easy, right? Like magic you have a new branch to write your bugfix or update in and it's isolated from the main line of your code. If you're working on an issue in the Issues list for the main Joind.in repo, use the naming convention "joindin-[issue-num]" for your branch name - that makes it super simple for us to know what's in there.

**3a. Database Patches**

If you need to include a new patch, then create the SQL needed and add it to the next patch number in the /doc/db directory.  You need to include a line that looks like this:

```sql
INSERT INTO patch_history SET patch_number = 17;  
```

The number in that line should match the filename of your new patch number.

**4. Push your code and make a pull request**

When you're done making your changes, you'll need to push up your changes to your fork so we can grab them. With them all checked in, push them:

```bash
git push origin joindin-42
```

This pushes everything in that branch up. Then you can go back over to the main Joind.in repo and issue a Pull Request (see that handy button in the top right? That's it!)

That lets us know that there's something new from you that needs to be pulled in. We'll review it and get back to you about it if we have any questions. Otherwise, we'll integrate it and let you know when it's in!

**The End***
Hope this guide helps you get started in contributing to the Joind.in project! If you still have questions, don't hesitate to send an email over to info@joind.in and we'll get back to you.  You can also grab us on IRC - we're in #joind.in on freenode