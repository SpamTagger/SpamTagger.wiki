# Contributing to SpamTagger Plus

SpamTagger Plus Community Edition has long been a popular Open-Source email filtering solution. While the project is guided by the SpamTagger Plus team, we are happy to accept contributions and feedback from whoever is gracious enough to help. Find more information below on how you can help make SpamTagger Plus better.

## Software License

Note that modifications and contributions to the project are bound by the terms of [the GPLv3](/SpamTagger/SpamTagger-Plus/blob/master/LICENSE.md).

## How to Contribute

Except for Translations, contribution should be made to this repository in the form of Issues and Pull Requests. Please read [this article](https://github.com/SpamTagger/SpamTagger-Plus/wiki/Using-GitHub) if you are new to making contributions via GitHub. Before opening either, we would ask that you search for existing and closed issues to see if they have been resolved or marked WONTFIX.

To open a Pull Request, you will need to fork the project, make changes to your fork and then use the Open Pull Request button within the GitHub WebUI to request that the changes be merged. Please ensure that you rebase your work on the latest changes from the master branch before opening the pull request.

## Cautions when modifying the SpamTagger Plus source (especially in production)

Given that the SpamTagger Plus source code is licensed under the GPLv3, you can feel free to modify it to meet your needs so long as your changes are likewise made available.

However, please note that modifications can have a detrimental impact on a machine running in production. SpamTagger Plus's [Updater4ST script]() performs updates by pulling changes from the upstream SpamTagger Plus repository. Changes to your local machine, or changing your origin repository to a different upstream can cause your machine to stop receiving updates.

For Enterprise Edition support you **must not change** any SpamTagger Plus file without our agreement in order to maintain your warranty and support level assistance.

If you break SpamTagger Plus code, your warranty will be void and our support time involved in restoring SpamTagger Plus will be charged at the rate of $200 USD per hour.

Assistance via GitHub issues is provided on a best effort basis. If you show a good faith effort to provide valuable contributions to the source code, we will do our best to provide assistance in that effort. If you are working on unsupported boutique modifications, we may provide some assistance, but will generally recommend that you return to the default specifications.

## Areas where we would appreciate your help

### Alpha/Beta testing of upcoming major release

We are looking for tester of the upcoming major release, currently codenamed [SpamTagger Plus](https://github.com/SpamTagger/SpamTagger-Plus/wiki/Contributing-Guide). Check out that link for ways to contribute to that effort

### Wiki Documentation

The [Wiki](https://github.com/SpamTagger/SpamTagger-Plus/wiki/) for this repository could always use more work. It some guides are known to contain broken links (some even link to `https://broken.link` as a placeholder). Some pages contain `[TODO]: <> (comments)` with recommended enhancements already in place. Many could use screenshots to enhance their usability. The FAQs don't have enough Qs. Finally, all new topics on different production environments or use-cases are welcome!

### Translations 

If you want to contribute to a translation of SpamTagger Plus, you can do so with [Weblate](https://www.mailcleaner.org/translations/).

**PULL REQUESTS TRANSLATING THE INTERFACE IN THIS REPO WILL NOT BE ACCEPTED. YOU MUST USE WEBLATE**

### New features and bug fixes

Feel free to review the [Issues](https://github.com/SpamTagger/SpamTagger-Plus/Issues) and see if there is a feature or bug fix that you would like to work on. Please express your intention to do so within the issue before doing any work to make sure that our team has a chance to confirm that the feature is desired or the fix is needed and so that you don't end up duplicating effort. Feel free to suggest your own features and fixes if they have not already been discussed and ruled out.

Note that feature development for the current release of SpamTagger Plus is largely frozen while we work on SpamTagger Plus. New features developed by our team will be added there and will likely not be backported. If you would like to add features to the current release, they will be considered, but we will not provide much help on these.
