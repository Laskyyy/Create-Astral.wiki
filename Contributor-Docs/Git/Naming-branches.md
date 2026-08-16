⇐ Previous page: [Setting the upstream repository](Cloning-with-SSH)

---

## Navigation

### On this page:

* [Branching strategies](#branching-strategies)
* [Making a new branch](#making-a-new-branch)
    * [Making a new branch in VSCodium](#making-a-new-branch-in-vscodium)
    * [Making a new branch via the command line](#making-a-new-branch-via-the-command-line)

## Branching strategies

Recall from the last article that we aimed to make our contributions using this thought process:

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

We'll explain this a bit more here - but once you know what it means, you should be able to refer to the diagram if you ever get stuck.

Hopefully you have set your upstream remote in Git to Laskyyy's Create: Astral. If not, please read up on that at [Setting the upstream repository](Setting-the-upstream-repository).

In this article, we'll explain the best practice for branching on a forked repository, keeping your contributions organised, and preventing conflicts when merging your branches back into upstream. This is what's called a 'branching strategy'.

**IMPORTANT**: You can, and should, create *as many branches as you'd like!* Don't be scared to make new branches for different contributions - it keeps things organised and, most importantly, separate! Use the tools to your advantage. Just keep in mind: **one** branch per **one** contribution.

> Note: A "contribution" in this case is a *single* feature, or a *single* bug fix.

## Making a new branch

### Making a new branch in VSCodium

It is recommended to use this method as it is easier to learn than a series of commands. Open your local clone of your fork in VSCodium.

In the bottom left of the window, there should be a button labelled `Astral-Experimental` or `main` with a little 'reload' symbol to the right of it. 

![Branch selector](images/branch_selector.png)

Click on the text (not the reload symbol) as outlined in the above image. The search bar at the top of the window should now open.

![Branch context menu](images/branch_context_menu.png)

Click on "Create new branch from..." and type in "upstream" - there should now be a few options listed.

![Upstream branches](images/upstream_branches.png)

Now you need to decide if you're **fixing a bug** or **doing something else**.

Choosing whether or not your contribution is a bugfix or not helps with mitigating merge conflicts, and allows us to prioritise bugfixes to get released on a more regular schedule.

- If you **are fixing a bug**, you need to select `upstream/main` and name your branch `fix/<description>` - where `<description>` is a short couple of words describing the branch. A good example is `fix/stone-growth-chamber-quest-typo`.

- If you **are not fixing a bug**, you need to select `upstream/Astral-Experimental` and name your branch `feature/<description>` - where `<description>` is a short couple of words describing the branch. A good example is `feature/stone-growth-chamber-redesign`.

Naming branches like this helps keep your forked repository organised at a glance.

If you ever get stuck, you can refer to the diagram at the top of this article.

---

Next page: [Opening pull requests](Opening-pull-requests) ⇒