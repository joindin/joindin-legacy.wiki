If you're already familiar with git and how Github works, there's only a few steps you'll need to be able to submit 
to the project.

***1. Set up your repo***

The first step is pretty easy - fork the main Joind.in repo and set up your own local version (*git clone*)

***2. Set up a remote for the main repo***

Make a new remote for the main Joind.in repo with *git remote*:

```bash
git remote add joindin-master git://github.com/joindin/joind.in.git
```

***3. Make a branch for your changes***

Branches are a key part to how our project pulls in changes, so be sure when you're making branches, you name them after the bug you're working on. For example, if you're hacking away on Issue #42:

```bash
git branch gh-issue-42
git checkout gh-issue-42
```

Then, when you're ready to push those changes:

```bash
git push origin gh-issue-42
```

***4. Send us a pull request***

The easiest way for us to know that you've made a change is to send us a pull request through Github with a pointer to the branch when it's ready. We'll take it from there.

We'll review the patch and let you know one way or another if it's accepted or if it needs a little more work. If you have any questions about the process of just want feedback on the status of your submission, feel free to email us at info@joind.in!