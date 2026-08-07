...for all contributors to reference

---

<p style="text-align:left;">
    ⇐ Previous page: <a href="https://github.com/Laskyyy/Create-Astral/wiki">Home</a>
    <span style="float:right;">
        Next page: <a href="https://github.com/Laskyyy/Create-Astral/wiki/Git">Git</a> ⇒
    </span>
</p>

---

## Navigation

### In this category:

* [Git](https://github.com/Laskyyy/Create-Astral/wiki/Git)
    * [Forking the repository](https://github.com/Laskyyy/Create-Astral/wiki/Forking-the-repository)
    * [Cloning your fork locally](https://github.com/Laskyyy/Create-Astral/wiki/Cloning-your-fork-locally)
    * [Naming branches](https://github.com/Laskyyy/Create-Astral/wiki/Naming-branches)
    * [Opening pull requests](https://github.com/Laskyyy/Create-Astral/wiki/Opening-pull-requests)
    * [Using SSH and signing commits](https://github.com/Laskyyy/Create-Astral/wiki/Using-SSH-and-signing-commits)

* [Setting up a dev environment](https://github.com/Laskyyy/Create-Astral/wiki/Setting-up-a-dev-environment)
    * [Setting up a code environment](https://github.com/Laskyyy/Create-Astral/wiki/Setting-up-a-code-environment)
    * [Setting up a game instance](https://github.com/Laskyyy/Create-Astral/wiki/Setting-up-a-game-instance)
    * [Running the packwiz server](https://github.com/Laskyyy/Create-Astral/wiki/Running-the-packwiz-server)

* [Code contributions](https://github.com/Laskyyy/Create-Astral/wiki/Code-contributions)
    * [Code Style](https://github.com/Laskyyy/Create-Astral/wiki/Code-style)
        * [Naming variables](https://github.com/Laskyyy/Create-Astral/wiki/Naming-variables)
        * [Writing scripts](https://github.com/Laskyyy/Create-Astral/wiki/Writing-scripts)
        * [Type checking](https://github.com/Laskyyy/Create-Astral/wiki/Type-checking)

* [Asset contributions](https://github.com/Laskyyy/Create-Astral/wiki/Asset-contributions)

* [Accessibility contributions](https://github.com/Laskyyy/Create-Astral/wiki/Accessibility)
    * [Internationalisation and localisation support](https://github.com/Laskyyy/Create-Astral/wiki/Internationalisation-and-localisation-support)
    * [Translating](https://github.com/Laskyyy/Create-Astral/wiki/Translating)

### On this page:

- [Legal stuff](#legal-stuff)
- [The aim of this wiki](#the-aim-of-this-wiki)
- [Where to start](#where-to-start)

## Legal stuff

**YOU MUST REFER TO THE [LICENSE](https://github.com/Laskyyy/Create-Astral/blob/Astral-Experimental/LICENSE.md) BEFORE MAKING ANY PULL REQUESTS OR PERSONAL MODIFICATIONS.**

> ### Open source?
> 
> You may notice that Create: Astral is essentially All Rights Reserved (but we allow contributions). As we restructure our developer team over the coming months, we plan to change this. As such, we will be implementing the following in the near future:
>
> - A Developer Certificate of Origin agreement, to ensure contributors know exactly what rights they have over their contributions, and to ensure we know contributors have the right to contribute their contributions.
> - At least one OSI-approved, free (libre) and open source, copyleft, primary license for the repository.
>
> ### What does this mean for contributors?
>
> Since we never made you sign anything in the past, all the contributions to this repository are still your property, and by contributing, you have simply given us permission to use and distribute them as we wish in the format of this modpack.
>
> If you have made any substantial feature additions to the modpack, we will approach you to request that you allow us to license your works under the new primary license, or a more permissive (but compatible) license than the primary license.
>
> 'Substantial' features in this sense is anything that **ISN'T**:
> - (In terms of code) a bug fix, typo/grammar fix, copy-pasting a template and modifying the variables (e.g. KubeJS recipe templates)
> - (In terms of assets) a bug fix, typo/grammar fix, trivial changes (hue shifts, cropping, etc.), chore (file compression, file format conversions, etc.)
>
> Essentially, anything that isn't 'transformative', as non-transformative works aren't counted as 'intellectial property' by international copyright law, and as wuch we will not need to contact users that have submitted these types of contributions.
>
> ### When will you contact me?
>
> We have an internal list of contributors that we need to contact. Once we are in a better place to undergo a transition to the new license(s), we will contact all contributors on our list. We will announce the progress in our [Discord server](https://discord.gg/StW3Q5K8dJ) once we begin.
>
> As of writing, we have not begun this process.
> 
> If you are not contacted, but you have made contributions to the repository, you likely have not made any contributions that can be deemed as 'transformative'. If you believe this is an error, please get in touch via our [Discord server](https://discord.gg/StW3Q5K8dJ), or by emailing [@The-Shortman](https://github.com/The-Shortman) at shortman@shortrail.uk.

## The aim of this wiki

We recognise that, for many of our contributors, Create: Astral may be their first time interacting with Git and many of the other development tools that we use. It may potentially even be their first time delving into software development!

Most of us developers for this modpack were in the same shoes when we started, and over time we've adopted better practices and understanding of the tools we use, and we're improving the developer experience of this project all the time.

That's why this wiki assumes basically no knowledge of software development, whatsoever.

We have been, and continue to be, a gateway into software development, so we'd like to help contributors as much as possible. So, this wiki collates all of the necessary knowledge in one place, going all the way back to using Git.

We're trying to structure the order of articles logically, so that it's easy for more experienced developers to jump ahead to their comfort level and continue from there, while complete beginners can read through from the start in a more step-by-step fashion.

## Where to start

The sections in the standard contributor docs are split up into categories, depending on level of experience, and area of contribution.

### I've never touched software development before

Welcome!

Start with [Git](https://github.com/Laskyyy/Create-Astral/wiki/Git) if you're completely new to software development. After you've completed that section, move on to [Setting up a dev environment](https://github.com/Laskyyy/Create-Astral/wiki/Setting-up-a-dev-environment).

### I know my way around Git, but how do I set up the development environment?

We'd recommend taking a peep at the [Naming branches](https://github.com/Laskyyy/Create-Astral/wiki/Naming-branches) section of the Git category, so you know what we expect from pull requests.

Start with [Setting up a dev environment](https://github.com/Laskyyy/Create-Astral/wiki/Setting-up-a-dev-environment) if you've already forked this repository and cloned your fork locally. This section takes you through the process of getting a packwiz server and game instance running.

Maybe have a browse of the rest of the [Git](https://github.com/Laskyyy/Create-Astral/wiki/Git) category anyway, there may still be some more advanced things there which you might learn from!

### I've set up my developer environment, what now?

Depends on the type of contribution you want to make - that's where the other categories come in.

If you want to contribute **code or similar**, check out [Code contributions](https://github.com/Laskyyy/Create-Astral/wiki/Code-contributions).

If you're contributing assets, such as **textures, models, or sounds**, then have a look at [Asset contributions](https://github.com/Laskyyy/Create-Astral/wiki/Asset-contributions).

If you're here to improve the accessibility of the pack, such as **translating**, browse around [Accessibility contributions](https://github.com/Laskyyy/Create-Astral/wiki/Accessibility).

---

<p style="text-align:left;">
    ⇐ Previous page: <a href="https://github.com/Laskyyy/Create-Astral/wiki">Home</a>
    <span style="float:right;">
        Next page: <a href="https://github.com/Laskyyy/Create-Astral/wiki/Git">Git</a> ⇒
    </span>
</p>