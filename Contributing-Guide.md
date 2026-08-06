# Contributing to SpamTagger

SpamTagger is a fully Open Source, community-maintained email filtering solution. We are happy to accept contributions and feedback from whoever is gracious enough to help. Find more information below on how you can help make SpamTagger better.

## Software License

Note that modifications and contributions to the project are bound by the terms of [the GPLv3](/SpamTagger/SpamTagger/blob/master/LICENSE.md).

## How to Contribute

Except for Translations, contribution should be made to this repository in the form of Issues and Pull Requests. Please read [this article](https://github.com/SpamTagger/SpamTagger/wiki/Using-GitHub) if you are new to making contributions via GitHub. Before opening either, we would ask that you search for existing and closed issues to see if they have been resolved or marked WONTFIX.

To open a Pull Request, you will need to fork the project, make changes to your fork and then use the Open Pull Request button within the GitHub WebUI to request that the changes be merged. Please ensure that you rebase your work on the latest changes from the master branch before opening the pull request.

## Cautions when modifying the SpamTagger source (especially in production)

Given that the SpamTagger source code is licensed under the GPLv3, you can feel free to modify it to meet your needs so long as your changes are likewise made available.

However, please note that modifications can have a detrimental impact on a machine running in production.

Assistance via GitHub issues is provided on a best effort basis. If you show a good faith effort to provide valuable contributions to the source code, we will do our best to provide assistance in that effort. If you are working on unsupported boutique modifications, we may provide some assistance, but will generally recommend that you return to the default specifications.

## Tips for developing for (or around) the Bootc environment

Official SpamTagger appliances are deployed via VM images where the filesystem is version controlled by `bootc`. This deploys the container image as a read-only layer which includes the SpamTagger source code. This provides numerous advantages for users, but also introduces a bit of extra hassle for developers.

### Developing in a container

If you pull the official container image and run it with `docker`/`podman` the filesystem will not be read-only, since this image is not yet deployed with `bootc` (`bootc` ingests that image same image and adds the additional restrictions before writing the official VM disk images).

A fairly simple way to do this is to use [`distrobox`](https://distrobox.it). You can create a development container in Distrobox like:

```
distrobox-create -i ghcr.io/spamtagger/spamtagger-bootc:spamtagger-13 -n spamtagger --init
```

then enter the container:

```
distrobox-enter -n spamtagger
```

### Cautions about container image

The official container images clone this repository to `/opt/spamtagger`, however, in order to optimize for size, the Git history and metadata is removed. You are probably best off to just remove that directory and re-clone it:

```
rm -rf /opt/spamtagger
git clone https://github.com/SpamTagger/SpamTagger /opt/spamtagger
```

## Areas where we would appreciate your help

### Alpha/Beta testing of upcoming major release

We are looking for tester of the upcoming release. The migration to Debian Trixie, Bootc, and dozens of other less consequential changes have almost definitely been updated incorrectly or broken, and it will help immensely to have additional hands and eyes to verify that everything is working as expected.

We are not quite ready for active testers, but as soon as we are a [discussion](https://github.com/SpamTagger/SpamTagger/discussions) will be opened requesting volunteers and including the information necessary to get started. If you are interested, you can use the `Watch` function for this repository in GitHub and select `All activity` or `Custom` with `Discussions` enabled in order to get notified when new discussions begin.

There are a series of open Issues for the [Alpha Milestone](https://github.com/SpamTagger/SpamTagger/milestone/1) which track progress until a functional first release is available.

### Wiki Documentation

This [Wiki](https://github.com/SpamTagger/SpamTagger/wiki/) could always use more and better information. Some guides are known to contain broken links (some even link to `https://broken.link` as a placeholder). Others contain `[TODO]: <> (comments)` with recommended enhancements already in place. Many could use screenshots to enhance their usability. The FAQs don't have enough Qs. Finally, all new topics on different production environments or use-cases are welcome!

<!--
### Translations 

A translation system has not yet been set up for SpamTagger. We will likely renew the integration with Weblate, as was used for MailCleaner, but we may also look into existing resources existing sets of translation strings.
<!--
If you want to contribute to a translation of SpamTagger, you can do so with [Weblate](https://www.mailcleaner.org/translations/).

**PULL REQUESTS TRANSLATING THE INTERFACE IN THIS REPO WILL NOT BE ACCEPTED. YOU MUST USE WEBLATE**
-->

-->
### New features and bug fixes

Feel free to review the [Issues](https://github.com/SpamTagger/SpamTagger/Issues) and see if there is a feature or bug fix that you would like to work on. Please express your intention to do so within the issue before doing any work to make sure that our team has a chance to confirm that the feature is desired or the fix is needed and so that you don't end up duplicating effort. Feel free to suggest your own features and fixes if they have not already been discussed and ruled out.

Note that feature development for the current release of SpamTagger is largely frozen while we work on SpamTagger. New features developed by our team will be added there and will likely not be backported. If you would like to add features to the current release, they will be considered, but we will not provide much help on these.
