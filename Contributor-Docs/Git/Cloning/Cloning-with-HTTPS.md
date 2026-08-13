⇐ Previous page: [Cloning](Cloning)

---

## Navigation

### On this page:

* [Cloning via HTTPS](#cloning-via-https)
  * [Cloning over HTTPS using VSCodium's GUI](#cloning-over-https-using-vscodiums-gui)
  * [Cloning over HTTPS using the command line](#cloning-over-https-using-the-command-line)
* [Caveats of using HTTPS for cloning](#caveats-of-using-https-for-cloning)

## Cloning via HTTPS

Using Git over HTTPS is easier to get going with, however can be a bit more difficult if you start dabbling in things such as private repositories and commit signing.

> **If you would prefer a more robust setup**, we heavily recommend taking a look at the [Cloning with SSH](Cloning-with-SSH) page **instead of following the steps below**.

### Cloning over HTTPS using VSCodium's GUI

This method describes setup specifically using VSCodium or VSCode.

Make a new folder where you would like to store your Git repositories. I recommend naming it something along the lines of `git-repos` (cloning the repository will automatically make a `Create-Astral` folder inside there). Make note of where it is. A recommended place is in a **local** Documents folder. Make sure it **isn't on a cloud-synced folder**, as Windows 11 tends to be sneaky with that type of thing.

Open VSCodium. On the Welcome Page, select "Clone Git repository...".

![Clone repo button](images/clone_repo_vscodium.png)

At the top search bar that opens, paste in the HTTPS link you copied earlier.

![Paste in the HTTPS link](images/paste_git_https_link_vscodium.png)

It will now prompt you to choose a folder. Navigate to the folder that you made earlier and select that one. Proceed with opening the cloned repository in VSCodium when it prompts you.

Tell VSCodium to "trust the authors of this workspace" if it prompts you.

![Trust authors](images/trust_authors.png)

### Cloning over HTTPS using the command line

This method should work regardless of the IDE you're using.

Make a new folder where you would like to store your Git repositories. Copy the full file system path/location of that new folder.

Open your terminal of choice and type in `cd [PATH_TO_FOLDER]`, where `[PATH_TO_FOLDER]` is the file system path you just copied. Use `Ctrl+shift+V` to paste into your terminal. Leave this terminal open for now.

In order to clone your new fork, go to your repository website, and click on the green "Code" button. Make sure `HTTPS` is selected, then copy the link. Make sure you're on your fork's repository, and that you aren't on the original Create: Astral repository before copying this link!

![HTTPS clone link](images/https_clone_link.png)

The link should look like `https://github.com/<YOUR_USERNAME>/Create-Astral.git`. Go back to your terminal and type out `git clone [THAT_LINK]`, where `[THAT_LINK]` is the HTTPS link you just copied from the repository. Use `Ctrl+shift+V` to paste into your terminal. 

Wait for it to finish downloading, and there will be a new folder inside that folder you made earlier. Open that with VSCodium.

![Opening folder with VSCodium](images/opening_folder_with_vscodium.png)

## Caveats of using HTTPS for cloning

HTTPS comes with a few downsides:

> **Credentials required for pushing**
> 
> While it's easy to *pull* commits from the remote repository over HTTPS, if you want to *push* your changes, you'll have to set up some additional form of verifying that you have the rights to push changes to the remote repository. This often gets messy as there's no single standard for this process.
>
> In order to do this on GitHub, you'll need an additional tool, such as Git Credential Manager (GCM). If you want, you can read more about how to authenticate for pushing over HTTPS on the [GitHub Docs](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git).

> **GPG key required to sign commits**
>
> If you end up cryptographically signing commits (which you should!) to verify that it is, in fact, *you* making those commits, if you aren't using SSH, the only other way to sign your commits is using a GNU Privacy Guard (GPG) key.
>
> You can set up and use a GPG key for signing commits, and documentation can be found [here](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key).

On the flip side, if you set up Git to use SSH instead, both of these problems will be handled without any further setup beyond setting up SSH itself. It's also fully built-in to Git, so it works anywhere, not just on GitHub.

Also, if you're already using an SSH key outside of Git to access other remote servers securely, you might as well use SSH for Git too.

---

Next page: [Cloning with SSH](Cloning-with-SSH) ⇒