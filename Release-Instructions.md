# SpamTagger Release Instructions

## 1. Overview

This document describes the steps to release new versions of packages and new images based on these packages. For more information on the release lifecycle and update expectations see [this document](/SpamTagger/SpamTagger/wiki/Release-Lifecycle).

SpamTagger images are composed of a [base Debian image](/SpamTagger/debian-bootc-core), [several](/SpamTagger/st-exim) [custom](/SpamTagger/st-mailscanner) [.deb](/SpamTagger/st-dcc) [packages](/SpamTagger/SpamTagger/tree/main/DEBIAN) built and [uploaded](/SpamTagger/debs) to our [APT repository](https://debs.spamtagger.org), with the additional necessary steps to make a [bootable container image](/SpamTagger/SpamTagger-Bootc).

As all of the links suggest, a bunch of individual projects must come together to produce a final image. Most of this process is automated. This document seeks to clarify how the automation works and which steps are still necessary.

## 3. Summary of Releases

At any given time, 3 branches are under active development for each package.

- "current" is the primary development target which produces packages for the "backports" Suite for the current stable Debian release. "current" versions of the BootC images are then built using packages from our "backports" repository.
- "testing" is for the next stable release of Debian and packages from this branch will not reach maturity until that version of Debian does. It does NOT represent upcoming features for the "current" branch. Changes will be ported to "testing" from "current" when it is convenient in order to ease the transition during and after Debian's freeze period for this release. It builds packages for the current "testing" Suite and "testing" images build using this package repository.
- "stable" is a mostly frozen version which diverges from "current" with the first release for a new Debian version. As with most Debian Stable packages, it should only receive updates for critical bugs and security fixes. It builds for the current "stable" Suite and images are built from this repository and uploaded to a private registry.

## 4. Summary of Packages

We strive to use as many upstream packages as possible and only build our own when they are not available or lack functionality that we need.

### MailScanner

MailScanner is responsible for coordinating all of the various filters on the MailCleaner appliance and logging all of their results to email headers. It is a slow moving project which is unlikely to see more than one or two releases during a Debian release cycle. If a feature release is made within the cycle, we should build it for "current" and "testing", but not for "stable". All three may received updates for security patches.

We currently [build a patched version](/SpamTagger/st-mailscanner) of this package which includes a handful of modifications that were made throughout the life of MailCleaner.

It is very likely that in the future we can take our modifications out of the MailScanner package itself and instead implement these as a plugin to MailScanner (see [this issue](/SpamTagger/SpamTagger/issues/23)).

### DCC

The Distributed Checksum Clearinghouse (DCC) is a decentralized mechanism for recognizing email contents which match known spams based on their checksum. It is also a slow moving project which is unlikely to see more than one release during a Debian release cycle. Feature releases should again be made within the cycle for "current" and "testing", but not for "stable". All three should received security patches.

We [build this](/SpamTagger/st-dcc) because there is no official Debian package provided upstream. We were using a build from the [OpenSuse Build Service](https://build.opensuse.org/package/show/home:voegelas/dcc), but it was not being built for the "testing" release and we could not be certain that it would continue to be maintained and distributed.

Unless the upstream project start producing Debian packages, we will need to continue to support this package.

### Exim

Exim is the Mail Transfer Agent used for SpamTagger and the most essential compontent to relay mail. It is a large project which sees several minor releases and patches per year, and usually at least one major release within a Debian release cycle. Feature releases should be made within the cycle for "current" and "testing", but not for "stable". Security fixes should be applied to whichever versions are impacted. Because of the complexity of Exim, we may opt to jump to the latest version which is patched upstream even for the "stable" release instead of trying to backport just the necessary patches to version which originially shipped with our "stable" images. There isn't currently tooling in [our repo](/SpamTagger/st-exim) to do otherwise.

While Debian does provide a handful of Exim packages upstream, none currently support the full feature set used by SpamTagger, so we must continue building it ourselves for as long as this is true.

### SpamTagger

We provide our own metapackage which defines the dependencies for the SpamTagger appliance, including each of the packages just mentioned, as well as scripting to set up the necessary users, directories and services, and the SpamTagger application code.

We should expect several commits per week on most weeks in this repo, and thus new package releases. Feature releases should be made for "current" first, and must be ported to "testing" at our earliest convenience. Feature release should not be ported to "stable" unless there is extremely high demand and that feature has been well tested in "current" first. Security fixes should be applied for all impacted releases.

Since we control the versioning and lifecycle of this package, we have a great deal of flexibility over when and how we tag new releases.

## 5. Building Debian Packages

All of the Debian packages which we produce, discussed above, are largely built automatically but require some manual intervention to initiate.

### Upstream Version Detection

Each of the packages has a GitHub Workflow to check for newer releases upstream. If one is discovered, it will open an issue in the respective repository which includes the instructions to trigger a new release. The exception to this is our own `spamtagger` package which is developed in-house and will thus have releases as we deem them to be necessary.

### Triggering A Package Build

These packages are built by creating a Git Tag with the version and package suite. Since Exim updates most often, we will use this as the example.

When the GitHub Action detects a new version of Exim is available, it will create an issue like [this one](/SpamTagger/st-exim/issues/3). It comes with a sist of tasks which outline the whole process specific to that package. These steps are discussed in more detail here.

## 4. Version conventions

Perhaps it is valuable to start by clearly distinguishing between the significant versions for each release:

- Git Tag: `v0.4.0-trixie-updates`
- Upstream version: `0.4.0`
- Debian suite: `trixie-updates`
- Debian package revision: `0.4.0-1+trixie-updates`

The Git Tag will be used as the input for the build workflow and the other three will be inferred from that. The package revision number `-1` is inferred from the existence or not of any other packages with the same version.

Please read the [`Release Lifecycle`](/SpamTagger/SpamTagger/wiki/Release-Lifecycle) document thoroughly to understand how this package should be versioned. This document will provide a summary only.

### Git Tag

Git tags which are to be built into packages must have a leading `v` followed by the full semantic version number, followed by a `-` and the target Debian Suite. For example:

- `v0.4.0-trixie-updates` will build `0.4.0` for our "current" release, where `trixie` is the current Debian Stable version. This tag should be made against a commit on the `current` branch.
- `v0.4.0-forky` will build `0.4.0` for our "testing" release, where `forky` is the current Debian Testing version. This tag should be made against a commit on the `testing` branch.
- `v0.3.2-trixie` will build `0.3.2`  for our "stable" release, where `trixie` is the current Debian Stable version. This tag should be made against a commit on the `stable` branch.

Do not tag a release until the commit is ready to publish. The commit which is being tagged must be pushed to GitHub before the tag gets pushed, otherwise the release workflow will be kicked-off against the wrong commit.

### Upstream version

For all packages except `spamtagger` this is the actual version from the source repository which we are seeking to download and package. Current version at the time of writing are : `4.100.1` for Exim, `5.5.3-2` for MailScanner, and `2.3.169` for DCC.

For the `spamtagger` package, this is the version that we would point other packagers to, if they wanted to build distribute their own version of the package. We will have the three actively maintained versions at any given time, as previously discussed, but if we were to point others to one, it would be the "current" release. These versions are created by the act of making Git Tag, as the build workflow will checkout the Git repo at that tagged commit.

### Debian suite

This version refers to the "Suite" value in the relevant `/etc/apt/sources.list.d` file. This Suite value lets the admin select their update cadence. Typically, most repositories just use the Debian version's codename (eg. `trixie` for Debian 13), but more actively updated alternatives also exist. For example, official Debian repositories support an `experimental` suite as well as `-backports` and `-updates` suffixes for each codename.

Our release images use:

- The `-updates` suffix for the current Stable codename (`trixie-updates`) for our "current" images.
- The current Stable codename (`trixie`) for our "stable" images.
- The current Testing codename (`forky`) for our "testing" images.

### Debian package revision

Debian APT repositories follow a specific versioning scheme in order to be able to distinguish between upstream versions, distribution targets, as well as the revision of the package within the APT repository in the event of packaging related changes (eg. a change of maintainer contact information, with no change to the package).

The format, as it is relevant to us, is: `<upstream_version>-<package_revision>+<distribution_target>` which gives us our final package version like `0.4.0-1+trixie-updates`.

## 5. Accomodating upstream changes

For the non-`spamtagger` packages, it will be necessary to ensure compatibility with upstream changes. Especially with Exim, new release can require changes to dependencies, build options, or our default configuration files.

The release notes for the upstream package should be reviewed in detail and we should test by running the `build-and-extract.sh` command manually, then installing the package in a mutable environment to test that the package installs, starts, and processes some traffic without issue.

Note that `st-mailscanner` relies on patches which are generated by comparing the [`MailScanner-v5`](/SpamTagger/MailScanner-v5) repo to the upstream repo. We need to rebase that repo off of the upstream changes, otherwise the generated patch files may revent any of the upsteam changes.

## 6. Git branching, merging and tagging

Here is the complete workflow starting from the publishing of the last release, to the publishing of a new release.

Most development should be done on the `main` branch. Ensure that you are on this branch and that you are up-to-date with upstream:

    git switch main
    git pull --rebase

If you get any errors, it is likely that you have unstaged commits which should be stashed, or committed changes which conflict with upstream changes which need to be resolved. If this is meaningful work, you should resolve these before proceeding. If not, you can `git reset --hard` to clear out all divergences from the current `HEAD` and then pull again.

Most new work for the `spamtagger` package should be done on a feature branch in order to allow for proper segregation of unrelated changes. You should create a new branch from the newly up-to-date `main` branch and switch to it like:

    git branch my_feature
    git switch my_feature

For the other packages, it is likely that the only work being done for most releases is directly related to integrating upstream changes into our package. Often this doesn't require changing anything, since the Git Tag will automatically pull the new source from upstream and we won't need to make any changes to accomodate this new version (see: [Accomodating Upstream Changes](#5.-Accomodating upstream changes)). In this case, you can just skip to actually creating and pushing the tag.

When you have completed work on your changes, they need to be commited. Either stage individual files as you complet work on them like `git stage path/to/file` then `git commit` everything which is staged when you are done, or enumerate any staged or unstaged files within the commit command to commit them in a single step `git commit path/to/file other/file`, or commit every changed file with `git commit -a`. If you've added new files, you'll need to add them with `git add path/to/file` before they can be committed. Be sure not to add build files or secret files. These can be exempted by including them in `.gitignore`.

After commiting, you can push the commits upstream with `git push`. If you are working on a banch which does not yet exist upstream, you will need to create it with `git push --set-upstream origin my_feature` where `origin` is the default name of the remote repo in the `.git/config`.

From GitHub, you can then open a Pull Request against the target branch.

Upon the changes being present on the target branch, you need to chagnge to the branch, pull the changes, create a tag, then push that tag:

    git switch current
    git pull --ff-only
    git tag -a v0.4.0-trixie-updates -m "SpamTagger 0.4.0 Release"
    git push origin v0.4.0-trixie-updates

Replace branch and tag with the actual target/version.

## 6. Release workflow responsibilities

For a valid tag, the workflow should:

1. Check out the exact tagged commit.
2. Parse and validate upstream version and target.
3. Update the changelog with all commits notes since previous realse. `testing` releases and releases prior to `1.0.0` should be flagged as `unstable` in the changelog notes.
4. Determine the next Debian revision by inspecting published package versions for that target.
5. Substitute final version and installed-size metadata in `DEBIAN/control` file.
6. Build the `.deb` and inspect its metadata and contents.
7. Generate per-package checksums and a combined `SHA256SUMS`.
8. Sign the combined checksum file.
9. Publish package, checksums, signature, and generated notes as GitHub Release assets.
10. Trigger `SpamTagger/debs` in order to rebuild the APT repository and HTML index with the new package.

The `spamtagger` package should also trigger a rebuild of the relevant `SpamTagger-Bootc` images.

## 7. Porting changes between branches

After a fix or feature is committed in `current` identify if it is needed for `stable` and make this the next priority if it is. For this and the `testing` branch, the simplified version of how to port the changes wolud be to:

1. Cherry-pick, merge appropriate shared commits, or implement an equivalent fix.
2. Resolve runtime/API differences explicitly for `testing`.
3. Run tests on that branch's Debian/runtime target.
4. Commit the port.
5. Release it by following the tagging instructions.

For security and serious bugs, track affected branches until each has a tested fix or a documented reason it is not affected.

## 8. Failure and recovery

- **Build failed before publication:** Delete Tag. Fix errors. Push fixes. Push new Tag again.
- **Package published but repository update failed:** Fix errors and re-run APT repository build workflow.
- **Published package contains an error:** Fix errors. Delete Tag. Push fixes. Push Tag again. The workflow will detect the existing revision(s) with the same version and will increment the revision.
- **Incorrect tag:** Ideally stop the build before it is published. Delete the Release and Tag, if created. Push correct tag. If incorrect tag which supercedes the actual version is attempted it should fail for any package other than `spamtagger`. For `spamtagger` we may need to issue an advisory to `apt-get install spamtagger=<correct_version>`, when it is ready.
- **Wrong target:** Ideally stop the build before it is published. For packages other than `spamtagger` the upstream version is likely to match, so the incorrect target should be fairly inconsequential, although we may not want to push newer packages to `stable`. If necessary, delete the Release and Tag and re-run the APT repo build.

## 9. Post-release checks

- Confirm the GitHub Release points to the intended tag and commit.
- Verify package filename, version, architecture, and dependencies.
- Verify checksums and signature.
- Confirm the repository workflow completed.
- Confirm the package is in the intended APT suite and not unintentionally published to incompatible suites.
- Test installation from APT on a clean, mutable VM or container for the target Debian release.
- Record follow-up work and cross-branch ports to the automatically opened Issue, or an new one..
- Close the Issue when all required targets have been updated.

## 10. Building new SpamTagger-Bootc images

[`SpamTagger-Bootc`](/SpamTagger/SpamTagger-Bootc) images are the official way to implement a SpamTagger appliance. These images also build automatically with GitHub Actions and are triggered in two ways:

* A new version of [`debian-bootc-core`](/SpamTagger/debian-bootc-core) is available. These are built weekly from the currently available `slim` package for the "stable" and "testing" releases of on [Docker Hub](https://hub.docker.com/_/debian). This represents the accumualation of all upstream bug and security patches which have already been vetted by the Debian community and are suitable for immediate deployment to all appliance with minimal scrutiny.
* A new build of our `spamtagger` package completes successfully. This represents a new release of the application which we have deemed to be worthy of a new release. The builds are made from the specific branch and given a specific tag so that the new package will only be picked up by that version of the `SpamTagger-Bootc` package. The `DEBIAN/control` file included with this release will define the versions of the other packages which are also suitable to be installed. So, to release a new image with an updated `st-exim` package, we need to push a new `spamtagger` package even if the only change is to that entry in the `DEBIAN/control` file.

### New image release cadence

The rollout schedule for new images is being determined in an ongoing [issue](/SpamTagger/SpamTagger/issues/94).
