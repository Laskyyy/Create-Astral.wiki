<p style="text-align:left;">
    ⇐ Previous page: <a href="https://github.com/Laskyyy/Create-Astral/wiki/Contributor-Docs">Contributor Docs</a>
    <span style="float:right;">
        Next page: <a href="https://github.com/Laskyyy/Create-Astral/wiki/Forking-the-repository">Forking the repository</a> ⇒
    </span>
</p>

---

## Navigation

### In this category:

* [Forking the repository](https://github.com/Laskyyy/Create-Astral/wiki/Forking-the-repository)
* [Cloning your fork locally](https://github.com/Laskyyy/Create-Astral/wiki/Cloning-your-fork-locally)
* [Naming branches](https://github.com/Laskyyy/Create-Astral/wiki/Naming-branches)
* [Opening pull requests](https://github.com/Laskyyy/Create-Astral/wiki/Opening-pull-requests)
* [Using SSH and signing commits](https://github.com/Laskyyy/Create-Astral/wiki/Using-SSH-and-signing-commits)

### On this page:

* [What is Git?](#what-is-git)
* [What isn't Git?](#what-isnt-git)
* [Installing Git](#installing-git)
* [Integrated Development Environments](#integrated-development-environments)
* [Configuring Git](#configuring-git)

## What is Git?

From https://git-scm.com, the Git website:

> *Git is a [free and open source](https://git-scm.com/about/#free-and-open-source) distributed version control system designed to handle everything from small to very large projects with speed and efficiency.*

While Git isn't the only version control system (VCS) out there, it is by far the most popular. Having the skills to use Git is incredibly valuable in any software development.

## What isn't Git?

It's quite easy to get **Git** and **GitHub** confused with each other.

In short: Git is not GitHub. GitHub is what is known as a **source forge**, a place that hosts repositories of source code, such as the Create: Astral repository you're probably reading this off of.

Git is not entirely confined to GitHub, and there are many such distinct source forges that host Git repositories. If you don't like GitHub, there are plenty of alternatives like [Codeberg](https://codeberg.org), [GitLab](https://about.gitlab.com/), [Gitea](https://about.gitea.com/), [BitBucket](https://bitbucket.org/) and many more.

> **Developer note:**
>
> The Create: Astral team is internally debating whether or not we should move to a different platform due to our growing dislike of how GitHub's parent company, Microsoft, is treating the platform.

## Installing Git

Official releases of Git are available for Windows, macOS, and Linux.

You can get Git from the website: https://git-scm.com/install/

> If you use Linux, it's likely your distro already has Git installed. You can check if you have Git installed by running `git --version` in your terminal.

## Integrated Development Environments

Integrated Development Environments (IDEs) are essentially fancy text editors for software developers. They provide mountains more functionality than a plain text editor like Notepad. 

> **Developer note:**
>
> If I find you using Notepad++ for software development I will personally eat your entire monitor in one bite.

We recommend [VSCodium](https://vscodium.com/#install), which is exactly the same as VSCode, but without the Microsoft spyware. It's a great choice for beginners, as it has a built-in, easy-to-use Git GUI.

The rest of this documentation will assume you're using VSCode/ium as your IDE.

## Configuring Git

Now that you have Git installed, open your terminal if you're on Linux or macOS, or search for the application 'Git Bash' if you're on Windows.

For this step you'll need to know the **username** (not display name!) and **public email address** of your GitHub account. Go to your account settings, then under the Access category, select Emails.

If you have "Keep my email addresses private" enabled, you will need to use the 'noreply' email address in bold underneath that toggle option. Mine would be `78680166+The-Shortman@users.noreply.github.com`, for example.

If this isn't enabled and you wish to not have your real email address attached to your account, enable the option now, and copy the bold 'noreply' email.

Now, do the following commands in the terminal or in Git Bash (make sure to replace the words in square brackets with the correct values as you found earlier):

```bash
git config --global user.name "[YOUR GITHUB USERNAME]"
git config --global user.email "[YOUR GITHUB PUBLIC EMAIL]"
```

As an example using my GitHub username and 'noreply' email (this is an example, don't use these values, use your own!):

```bash
git config --global user.name "The-Shortman"
git config --global user.email "78680166+The-Shortman@users.noreply.github.com"
```

For a more advanced Git setup beyond the above steps, including a way to setup your configs to avoid impersonation, refer to [Using SSH and signing commits](https://github.com/Laskyyy/Create-Astral/wiki/Using-SSH-and-signing-commits).

---

<p style="text-align:left;">
    ⇐ Previous page: <a href="https://github.com/Laskyyy/Create-Astral/wiki/Contributor-Docs">Contributor Docs</a>
    <span style="float:right;">
        Next page: <a href="https://github.com/Laskyyy/Create-Astral/wiki/Forking-the-repository">Forking the repository</a> ⇒
    </span>
</p>