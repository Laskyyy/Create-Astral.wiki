> Note that this is an opportunistic documentation: there was an opportunity to write it to a high quality given the circumstances, so it looks out of place for now!

---

## Navigation

### On this page:

* [Why would you want to yank a release?](#why-would-you-want-to-yank-a-release)
* [Yanking the release](#yanking-the-release)

## Why would you want to yank a release?

Sometimes you may find that you have already built the modpack using the handy-dandy [release workflow](https://github.com/Laskyyy/Create-Astral/actions/workflows/release.yml), but then you find a pretty major bug, or somebody reports one last minute.

There may even be a security issue, who knows?

In these situations, yanking a release may be necessary for valid reasons.

## Yanking the release

Yanking a release can be done in a few simple steps:

1. Go to the repository's main page at https://github.com/Laskyyy/Create-Astral

2. Click on the "[X] tags" button:

![Tags](images/git_tags.png)

3. Identify the release to yank and click on "Delete tag":

![Deleting the tag](images/delete_tag.png)

4. Now go to "Releases", identify the corresponding release to the tag you deleted, and delete the release:

![Deleting the release](images/delete_release.png)

5. Make sure all the necessary changes are made (and pushed to `main`), then re-release the pack from the [release workflow](https://github.com/Laskyyy/Create-Astral/actions/workflows/release.yml).