## Why should I do it

A Git branch is like an alternate dimension for your code. It copies the original code, allows you to create changes on the code, but any changes that are made in that "dimension" won't affect the original code. You later have the option of merging your changes with the original code when you've finished.

Branching is handy because it allows for better version control. The benefits are two-fold:
- At least one branch can maintain working, compilable code
- Multiple people can work on different features simultaneously without code conflicts

## How do I do it

Clone the github repo to your local machine.

```
git clone https://github.com/jwest60/taiko
```

You can list all the branches on your machine with the following command:

```
git branch
```

In this case, since you haven't checked out any branches, you should just see the master branch. To create a new branch:

```
git checkout -b NEW-BRANCH
```

You would replace the `NEW-BRANCH` portion with the name of your branch. The name of the branch is usually short but descriptive of the feature you want to work on. Checkout tells git that you want to switch to a different branch, and the `-b` flag tells git that the branch doesn't exist and must be created first.

You can double-check that you're on the correct branch by using `git branch` again.

Once you're sure you're on the right branch, you can make your changes as usual.

## Pushing Changes

Once you finish up with whatever feature you want to add, you can push the changes back to the master branch. You'll want to add everything and commit as usual, but when you push, instead of

```
git push -u origin master
```

you'll want to say

```
git push -u origin NEW-BRANCH
```

or alternatively, if you're already on the branch

```
git push -u origin HEAD
```

This pushes the changes to the repo. On the repo page, you'll see a little notification that says "Compare & pull request". Clicking this button redirects you to a page where you can create a pull request, which just means that you're going to request that your changes be merged onto the master branch.

Once your pull request is created, you can go ahead and merge it and close the branch. There will be prompts on the pull request for you to do this.

Once your changes are merged, you'll have successfully used a branch to write code and update master.


## Final Notes

Keep in mind that you'll need to update your master branch on your command line after merging a pull request, as you've just updated the master branch and your local environment doesn't know it yet.

```
git checkout master
git pull
```

This switches you back to the master branch and then pulls the latest changes from the repo.

To prevent your command line from getting clogged up by a bunch of branches, you can use

```
git branch -d BRANCH-NAME
```

To delete branches from your local environment so they'll no longer show up when you do `git branch`.