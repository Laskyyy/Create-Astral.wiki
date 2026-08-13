⇐ Previous page: [Cloning with SSH](Cloning-with-SSH)

---

## Navigation

### On this page:

* [Origin and upstream](#origin-and-upstream)
* [Why you want to set an upstream](#why-you-want-to-set-an-upstream)
* [Adding the upstream remote](#adding-the-upstream-remote)

## Origin and upstream

The terms 'origin' and 'upstream' will be used quite a lot in this documentation, so we'll give a brief overview.

Origin is the term given to the 'main remote', where your working repository is. In this case, if you've been following, that'll be **your fork of Create: Astral**.

Upstream is the term given to the original project, where you forked your repository from. In this case, that'll be **Laskyyy's Create: Astral**.

## Why you want to set an upstream

Contributing can get messy in open source. Git works off a system called 'branching', which is when you can *branch* different versions off each other within the same repository. If unchecked, this can lead to *merge conflicts*, which, if you've changed thousands of lines of code, can get overwhelming to solve.

When you fork a repository, you usually get the 'default branch', in this case `Astral-Experimental`. But this branch in your *origin* doesn't automatically stay up-to-date with the `Astral-Experimental` branch in the *upstream*. This can lead to your local work becoming based on a very outdated version of the upstream repository rather quickly.

For this reason, you can tell Git on your computer to use the *upstream* branch as a remote. If you migrated from HTTPS to SSH transfer in the [last article](Cloning-with-SSH#migrating-your-repository-from-https-to-ssh), you'll be familiar with switching the `origin` remote. In this article, you'll add a new remote called `upstream`.

We'll be using a decision process like the following when making new contributions:

```mermaid
flowchart TD;
    TypeOfBranch(Are we fixing a bug?);
    BugfixBranch(Make a new branch based off upstream/main);
    FeatureBranch(Make a new branch based off upstream/Astral-Experimental);
    BugfixChanges(Fix the bug);
    FeatureChanges(Work on the feature);
    BugfixPush(Push changes to origin/fix/#60;branchname>);
    FeaturePush(Push changes to origin/feature/#60;branchname>);
    BugfixPullrequest(Open a pull request to upstream/main);
    FeaturePullrequest(Open a pull request to upstream/Astral-Experimental);

    TypeOfBranch -->|Yes| BugfixBranch ==> BugfixChanges ==> BugfixPush ==> BugfixPullrequest;
    TypeOfBranch -.->|No| FeatureBranch ==> FeatureChanges ==> FeaturePush ==> FeaturePullrequest;
```

## Adding the upstream remote

1. Open VSCodium's embedded terminal with the following keybind:

```
Ctrl + `
```

2. Look at the existing remotes with `git remote`:

```sh
git remote -v
```

It will look similar to this:

```
origin https://github.com/username/Create-Astral.git (fetch)
origin https://github.com/username/Create-Astral.git (push)
```

3. Run `git remote set-url upstream` command followed by the remote URL of Laskyyy's Create: Astral repository:

```sh
# HTTPS URL
git remote set-url upstream https://github.com/Laskyyy/Create-Astral.git
```

If you have SSH set up, you can alternatively use the SSH link:

```sh
# SSH URL
git remote set-url upstream git@github.com:Laskyyy/Create-Astral.git
```

4. Verify that your change was successful:

```sh
git remote -v
```

The output should look like this if you use HTTPS transport:

```
origin https://github.com/username/Create-Astral.git (fetch)
origin https://github.com/username/Create-Astral.git (push)
upstream https://github.com/Laskyyy/Create-Astral.git (fetch)
upstream https://github.com/Laskyyy/Create-Astral.git (push)

```

Or like this if you use SSH transport:

```
origin git@github.com:username/Create-Astral.git (fetch)
origin git@github.com:username/Create-Astral.git (push)
upstream git@github.com:Laskyyy/Create-Astral.git (fetch)
upstream git@github.com:Laskyyy/Create-Astral.git (push)
```

---

**Attribution**

This article is partially derived from the [Codeberg Docs](https://docs.codeberg.org/security/ssh-key/), which is derived from the [GitHub Docs](https://docs.github.com/), used under CC-BY-SA 4.0 and CC-BY 4.0 respectively.

---

Next page: [Naming branches](Naming-branches) ⇒