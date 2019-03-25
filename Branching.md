## Why should I do it

A Git branch is like an alternate dimension for your code. It copies the original code, allows you to create changes on the code, but any changes that are made are made in that "dimension" and don't affect the original code.

Branching is handy because it allows for better version control. The benefits are two-fold:
- At least one branch will maintain working, compilable code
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

Checkout tells git that you want to switch to a different branch, and the `-b` flag tells git that the branch doesn't exist and must be created first.

You can double-check that you're on the correct branch by using `git branch` again.

## Final Notes