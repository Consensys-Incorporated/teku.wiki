For a more enjoyable version of this same page content, please view [this link](https://beta.kauri.io/article/43989eea892f4b15b1937990b354502d/so-you-want-to-contribute-to-artemis).

## Find something to work on

In [this repo](https://github.com/PegaSysEng/artemis/), we’ve tagged some open items with [Good First Issue](https://github.com/PegaSysEng/artemis/issues?q=is%3Aissue+is%3Aclosed+label%3A%22good+first+issue+%3Ababy%3A%22) or [Help Wanted](https://github.com/PegaSysEng/artemis/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted+%F0%9F%86%98%22). These are likely to be fruitful starting points, but don’t feel limited by these if you see things in the code you think need fixing, or other work that needs doing. Help with testing is always appreciated.

Don’t be shy about jumping onto our [Gitter channel](https://gitter.im/PegaSysEng/artemis) to ask for advice or guidance. And do read our [guidelines for contributing](https://github.com/PegaSysEng/artemis/blob/master/CONTRIBUTING.md).

## Fork the repo
To make pull requests, you’ll need a copy of the Artemis repo under your own Github account. Simply visit the [main Artemis page](https://github.com/PegaSysEng/artemis/) in your browser and click the “Fork” button at the top right.

![](https://api.beta.kauri.io/ipfs/Qmb6S47s4kjT55WpjSgv3a96Rm463C3Qm4SB8L2dBeu2xp)

## Make a local copy
You’ll also need a local version to work on. In the below, `NAME` is your Github username. At your command line, do the following:

```bash
$ git clone https://github.com/NAME/artemis.git
```

Or, use this command if you have an ssh key, and modify things below accordingly:

```bash
$ git clone git@github.com:NAME/artemis.git
```

Check that your own Github repo is correctly set as the origin remote:
```bash
$ cd artemis
$ git remote -v
origin    https://github.com/NAME/artemis.git (fetch)
origin    https://github.com/NAME/artemis.git (push)
```

## Add the Artemis base repo as your upstream remote
The standard contribution workflow looks like this:

1. You keep your local repo up to date with any recent changes in the Artemis base repo (the upstream remote).
2. You commit changes and new code on git branches in your local environment.
3. You push your local branch to your own Github Artemis repo (the origin remote).
4. From there you create a pull request to the base Artemis repo, closing the circle.

Once you’re set up, this is all fairly straightforward. We just need to point your upstream remote to the Artemis base repo:
```bash
$ git remote add upstream https://github.com/PegaSysEng/artemis.git
$ git remote -v
origin    https://github.com/NAME/artemis.git (fetch)
origin    https://github.com/NAME/artemis.git (push)
upstream    https://github.com/PegaSysEng/artemis.git (fetch)
upstream    https://github.com/PegaSysEng/artemis.git (push)
```

## Write some code!
Your code needs to be committed to a local git branch. Choosing a reasonable name for the branch helps avoid confusion if you’ve got several on the go.

```bash
$ git checkout -b implement-feature-x
```

Once you have made some changes, commit them to the branch with a [good commit message](https://chris.beams.io/posts/git-commit/).

```bash
$ git add the/modified/file.java
$ git commit -m "Implement feature x"
```

## Rebase from upstream

While you were writing your code, other changes may have been made in the base (upstream) repo. It is good practice to rebase your code to take this into account. It’s possible that your changes will conflict with other changes, in which case you might need to do some fixing up.

```bash
$ git fetch upstream master
$ git rebase upstream/master
```

## Make sure everything still works

```bash
$ ./gradlew spotlessApply clean build test
```
You’re looking for a nice `BUILD SUCCESSFUL` message.

## Push your changes to origin

This will push your local branch to your own forked version of the Artemis repo:

```bash
$ git push origin implement-feature-x
```

## Submit a pull request

A “pull request” asks the maintainers of the repository to pull in your code changes.

When you push a branch to your own Github/artemis repo and then visit the page in your browser, you should see a banner like this one (only with your name and branch name).

![](https://api.beta.kauri.io/ipfs/QmckcRcvkqPdNd8XjaVtn9NvLYTtTFuapZBbtUsqqNKcn2)

Clicking on the green button allows you to review the code changes and to complete the template commit message. If you want to make further updates, you can simply make more commits to your branch by going back to step #5 (you can do this before or after creating the PR).

On your first commit, you will be asked to sign the [Contributor License Agreement](https://gist.github.com/rojotek/978b48a5e8b68836856a8961d6887992) to confirm that you are fully on-board with the open source nature of this project. Just click the link and follow the instructions.

![](https://api.beta.kauri.io/ipfs/Qmaa5hzHHfWudcW6fjL12rs6LCMvhjiVQ9G6Vk2F9PEYh7)

And that’s it! Some automatic checks are run, then one of the team will review your PR. There may be some Q&A and perhaps some updates. Finally, your PR will be merged, and you’ll be an Ethereum 2.0 Core Dev 😃.