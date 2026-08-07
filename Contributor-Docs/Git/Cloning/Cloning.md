⇐ Previous page: [Forking the repository](Forking-the-repository)

---

## Navigation

### In this section:

* [Cloning with HTTPS](Cloning-with-HTTPS)
* [Cloning with SSH](Cloning-with-SSH)

### On this page:

* [Methods of cloning](#methods-of-cloning)

## Methods of cloning

Cloning a Git repository means copying your remote repository (e.g. from GitHub) onto your local machine, so you can actually work on it in a proper environment.

There are two methods of cloning a repository that we'll go over here: HTTPS (HyperText Transmission Protocol Secure) and SSH (Secure SHell).

> **Developer note:**
>
> In my opinion, the best way to clone any of your personal repositories is **over SSH**. I would not recommend HTTPS if you plan to push changes to the remote repository, however it is still doable.
>
> In the short term, HTTPS might be easier to set up, but if you want to push changes directly from your local device, you should probably opt for **cloning via SSH**. If you decide to use SSH instead of HTTPS, jump straight to [Cloning with SSH](Cloning-with-SSH).
>
> If you'd like some more context, take a look at the [Caveats of using HTTPS](Cloning-with-HTTPS#caveats-of-using-https-for-cloning) section of the [Cloning with HTTPS](Cloning-with-HTTPS) article.

There is a third way to clone, specific to GitHub, which is using the GitHub CLI (Command Line Interface) tool. This won't be covered here, and it isn't recommended, as GitHub CLI only works with GitHub, and isn't compatible with other Git source forges. The other two methods should work anywhere as long as you're using Git.

---

Next page: [Cloning with HTTPS](Cloning-with-HTTPS) ⇒