⇐ Previous page: [Cloning with HTTPS](Cloning-with-HTTPS)

---

## Navigation

### On this page:

* [Installing SSH](#installing-ssh)
  * [Installing SSH on Linux and macOS](#installing-ssh-on-linux-and-macos)
  * [Installing SSH on Windows 10 and 11](#installing-ssh-on-windows-10-and-11)
* [Generating your SSH keys](#generating-your-ssh-keys)
* [Uploading your public key to GitHub](#uploading-your-public-key-to-github)
* [Test the SSH connection](#test-the-ssh-connection)
* [Setting up Git with SSH](#setting-up-git-with-ssh)
* [Cloning via SSH](#cloning-via-ssh)
  * [Cloning via SSH using the command line](#cloning-over-ssh-using-the-command-line)
* [Migrating your repository from HTTPS to SSH](#migrating-your-repository-from-https-to-ssh)
* [Avoid re-typing your passphrase](#avoid-re-typing-your-passphrase)

## Installing SSH

When using SSH, you'll be exchanging information between a client (your computer) and a server (in this case GitHub), using an encrypted connection formed by an asymmetric key pair, made up of a **private key** and a **public key**.

> **Private keys must never leave the device they were generated on.** Do not transfer private keys between devices or post them online in any form. This can lead to your key pair becoming compromised! If you have multiple devices, such as a desktop and a laptop, perform the steps below for **each device, separately**.

### Installing SSH on Linux and macOS

If you're on Linux or macOS, the OpenSSH client should already be installed and active on your system. You can check by running `ssh` in your terminal - if it returns a "usage" text, you have it installed.

If, for some reason, it doesn't return anything, just look up "how to install openssh on [operating system/linux distro]" - it won't be covered here, because there are many, many Linux distros with different package managers, and hence different ways of installing software.

### Installing SSH on Windows 10 and 11

If you're on Windows 10 or 11, you might already have OpenSSH installed and active. Open PowerShell or Windows Terminal and run `ssh` - if it returns a "usage" text, you have it installed.

It is, however, likely that OpenSSH is not active on your system. In this case, follow these steps:

- Click the **Start** button (or hit the **Windows key**), then click **Settings**. Then, click on the **Apps** category.

![Windows apps settings](images/windows_apps_settings.png)

- Click on the big `+` symbol next to **Add a feature** at the top of the **Optional Features** window. It will open a window looking like below.

![Windows optional features](images/windows_optional_features.png)

- Scroll down to **OpenSSH Client**, check the box, and click **Install (1)**.

- Wait for the installation to complete, then validate the installation by running `ssh` in PowerShell or Windows Terminal. Try restarting your computer if this doesn't work.

## Generating your SSH keys

This step is universal for all operating systems. Ensure you have the OpenSSH client installed on your computer.

Open your terminal on macOS or Linux, or open PowerShell or Windows Terminal on Windows. Type in `ssh-keygen -t ed25519`. 

> This will generate an **asymmetric key pair** with the Ed25519 signature scheme, based on elliptic curves. This is much more secure than using an RSA-based key pair, which you may have generated in the past if you've used PuTTY before.

The terminal will ask you where you want to save the key pair. The default location is fine (`[home directory]/.ssh/id_ed25519`) so just hit enter.

![SSH Keygen](images/ssh_keygen.png)

You'll also be prompted for a password. If you want the extra security, feel free to give it a password, however you'll be asked to use it every time you use the key, including when you push commits later on. It's perfectly fine to leave the password blank, however that means the private key will remain unencrypted in your user space. Ultimately, the decision is yours.

It will prompt you to re-enter the password. If you didn't give a password, just hit enter again.

Your key will be saved in two separate files: `.ssh/id_ed25519` and `.ssh/id_25519.pub`. The file ending in `.pub` is your public key, and the one without a file extension is your private key. If you can't see the `.ssh` folder in your file explorer, you will need to enable hidden files in its settings.

If you wish, you can change the name of the files to whatever you want. Just make sure you know what they are - I'd recommend a naming scheme similar to `id_25519-[date generated]-[purpose]`. It's good practice to generate a new key pair every now and then. I recommend doing it every 2-5 years if you like the vigilance.

> **Private keys must never leave the device they were generated on.** Do not transfer private keys between devices or post them online in any form. This can lead to your key pair becoming compromised! If you have multiple devices, such as a desktop and a laptop, perform the steps above for **each device, separately**.

## Uploading your public key to GitHub

Identify which key is your **public** key. This should be the file ending in `.pub`. Open it in a plain text editor like Notepad (or even VSCodium) and copy the full text within by pressing `Ctrl+A` then `Ctrl+C`.

Log in to GitHub and go to your account settings. Find the **SSH and GPG keys** option.

![SSH and GPG keys](images/ssh_and_gpg_keys.png)

Next to the **SSH keys** title, there is a green "New SSH key" button. Click on it.

![New SSH key](images/new_ssh_key.png)

Give it a **Title**, something along the lines of `[device]-ed25519-[date]` so you know exactly what it's for, and when it was generated.

Under **Key type**, leave it as **Authentication Key**. We'll come back to this in a bit.

Under **Key**, paste the public key you copied earlier. Click the green "Add SSH key" button.

![Adding new SSH key](images/add_new_ssh_key.png)

Back at the list of SSH keys, click the "New SSH key" button again and do the same steps as above, but this time, under **Key type**, set it to **Signing Key**. Once again, paste your public key in the big text box, and click the green "Add SSH key" button.

![Signing key](images/signing_key.png)

You should now have an Authentication Key and a Signing Key (which should have the same public key). In the screenshot below, I have one pair for my desktop, and another pair for my laptop.

![Complete SSH pairs](images/ssh_keys_complete.png)

## Test the SSH connection

Add an entry at the bottom of your `[home directory]/.ssh/config` file:

```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/<YOUR_PRIVATE_KEY_FILE>
```

Where the `<YOUR_PRIVATE_KEY_FILE>` is the name you gave to your private key file.

Do this test:

```sh
ssh -T git@github.com
```

> If this is your first time connecting to GitHub on your machine, you may be asked to verify the host's fingerprint. The GitHub fingerprints can be cross-referenced with the [GitHub Docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) if you want to make sure you aren't experiencing a man-in-the-middle attack.

After verifying the fingerprints, the output should look like the following:

```
Hi [username]! You've successfully authenticated, but GitHub does not provide shell access.
Connection to github.com closed.
```

This means your SSH key is recognised by GitHub, and you are free to continue with the rest of this guide.

## Setting up Git with SSH

Open your terminal or Git Bash as explained in previous articles. Run the following commands in order:

- Make Git use SSH to sign commits

```sh
git config set --global gpg.format ssh
```

- Set the SSH signing key to your **public** key

```sh
git config set --global user.signingKey '~/.ssh/<YOUR PUBLIC SSH KEY>'
```

- Sign commits by default

```sh
git config set --global commit.gpgSign true
```

## Cloning via SSH

Cloning your repository via SSH is rather simple. If you already have a repository set up with HTTPS transport, skip straight to [Migrating your repository from HTTPS to SSH](#migrating-your-repository-from-https-to-ssh).

### Cloning over SSH using the command line

This method should work regardless of the IDE you're using.

Make a new folder where you would like to store your Git repositories. I would recommend naming it `git-repos`. Make sure it isn't in a cloud-synced location like OneDrive, or even your Documents folder in some cases on Windows. Copy the full file system path/location of that new folder.

> If your Documents folder is cloud-synced, you can make another Local-Documents folder in your User directory.

Open your terminal of choice and type out `cd [PATH_TO_FOLDER]`, where `[PATH_TO_FOLDER]` is the file system path you just copied. Use `Ctrl+shift+V` to paste into your terminal. Leave this terminal open for now.

In order to clone your new fork, go to your repository website, and click on the green "Code" button. Make sure `SSH` is selected, then copy the link. Make sure you're on your fork's repository, and that you aren't on the original Create: Astral repository before copying this link!

![SSH clone link](images/ssh_clone_link.png)

The link should look like `git@github.com:<YOUR_USERNAME>/Create-Astral.git`. Go back to your terminal and type out:

```sh
git clone git@github.com:<YOUR_USERNAME>/Create-Astral.git
```

Use `Ctrl+shift+V` to paste the SSH link into your terminal if you don't want to type it manually.

Wait for it to finish downloading, and there will be a new folder named `Create-Astral` inside that folder you made earlier. Open that with VSCodium.

![Opening folder with VSCodium](images/opening_folder_with_vscodium.png)

## Migrating your repository from HTTPS to SSH

If you have already set up your repository for HTTPS transport, you can migrate to SSH rather easily. Ensure you have followed the rest of this article up to the **Cloning via SSH** section.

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
origin https://codeberg.org/knut/foobar.git (fetch)
origin https://codeberg.org/knut/foobar.git (push)
```

You might be using a different name than origin for your repository. If you do, remember to use that different name in the following steps.

3. Run `git remote set-url` command followed by the remote name and the remote’s URL:

```sh
git remote set-url <remote-name> <remote-url>
```

For example, to change the URL of `origin` to `git@github.com:username/Create-Astral.git` you would type:

```sh
git remote set-url origin git@github.com:username/Create-Astral.git
```

Your HTTPS URL used this format: `https://github.com/<user>/<repo>.git` The SSH URL uses this format: `git@github.com:<user>/<repo>.git` (optionally with `ssh://` at the beginning like this: `ssh://git@github.com/<user>/<repo>.git`).

Alternatively, you can find the SSH URL by going to your repository page on GitHub, clicking on the green Code button and copying the SSH URL.

![SSH clone link](images/ssh_clone_link.png)

Verify that your change was successful:

```sh
git remote -v
```

The output should look like this:

```
origin ssh://git@github.com/username/Create-Astral.git (fetch)
origin ssh://git@github.com/username/Create-Astral.git (push)
```

Or like this:

```
origin git@github.com:username/Create-Astral.git (fetch)
origin git@github.com:username/Create-Astral.git (push)
```

## Avoid re-typing your passphrase

If you added a passphrase to your SSH key, you can cache the passphrase for the session. Common desktop environments like macOS and GNOME will prompt you to do this.

Alternatively, you can do this directly from the command line like so:

```sh
eval $(ssh-agent)
ssh-add # enter your passphrase once, then it is cached
```

---

**Attribution**

This article is partially derived from the [Codeberg Docs](https://docs.codeberg.org/security/ssh-key/), which is derived from the [GitHub Docs](https://docs.github.com/), used under CC-BY-SA 4.0 and CC-BY 4.0 respectively.

---

Next page: [Setting the upstream repository](Setting-the-upstream-repository) ⇒
