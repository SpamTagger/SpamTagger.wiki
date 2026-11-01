# SpamTagger Release Lifecycle

## Purpose

This document defines the source branches, compatibility targets, release channels, and maintenance expectations for the SpamTagger appliance package and its associated application code.

## Branch model

Three release branches will exist at any given time:

- A "current" branch will target the current Debian Stable release (currently `trixie`) while providing and rolling application updates. This branch will serve as the primary development target. Packages built from this branch will build for the `trixie-updates` suite to provide the latest features on the current release. Eventually, this should function as the "Community" release, but for now will be the only release intended for production use.
- A "testing" branch will target the current Debian Testing release (currently `forky`) while porting achenges from the "current" branch on a best-effort basis. This branch exists in order to ensure a smooth transition for when this version of Debian enters its freeze period and eventually becomes Stable. Packages build from this branch will build for the `forky` suite. It should not be used except for testing and development during and after the freeze period.
- A "stable" branch will also target the current Debian Stable release (currently `trixie`) while providing only essential application updates within that Debian release cycle. This mimics the typical behaviour of a Debian Stable package, which is expected to receive only critical security and bug fixes. Exceptions may be made for extremely well-tested features which are in high demand. Packages build from this branch will build for the `trixie` suite. It will function as a "Enterprise" release. 

### Branch transitions

Upon `forky` entering it's freeze period, we will begin to work on building `forky` images. When they are ready we will:

- The existing "current" branch will be dropped and and the "testing" branch will become the new "current". This is why it is essential to have a smooth transition of all features from "current" ported to "testing" throughout the release cycle. Package builds will then be tagged the `forky-updates` suite. The VM images are built from the "current" or "stable" tagged BootC images, not a specific codename, so existing "current" (`trixie-updates`) appliances will automatically update to `forky-updates`.
- A new "testing" branch will be forked off of the new "current" and rebase off of `duke`. Actual development work to ensure compatibility for the new release will not begin in earnest for quite some time.
- We will take a few weeks or months without significant additions to the new "current" branch to ensure that it is stable. When it is thoroughly vetted, we will then drop the `trixie`-based "stable" branch, and fork a new "stable" branch from "current". Again, BootC "stable" images will then automatically update from a `trixie` appliance to a `forky` appliance.

BootC images are tagged with both a codename and a release, so it will be possible for users to `bootc switch` to `trixie` or a `trixie-<version>` image to hold back from upgrading, but we will not support these. We will never guarantee updates to any releases older than the current "stable" unless there is an extremely dire reason and a sufficient number of users who have held themselves back.

### Note on "Enterprise" release

While the "stable" branch is being discussed as an Enterprise release, note that nothing is hidden. Packages for the relevant `stable` release will still be produced and it will be possible of anyone to build a byte-for-byte identical appliance to an official Enterprise release. This would be possible by either forking the [`SpamTagger-Bootc`](/SpamTagger/SpamTagger-Bootc) repo and modifying the build to use the `trixie` Suite instead of the `trixie-updates` Suite, or by installing via a package in a non-Bootc environment. Neither of these would be officially supported environments, but they should be functionally identical.

The official Enterprise release would be a convenient mechanism for users who value stability over all else,and a potential revenue stream for SpamTagger. We would provide a private, authenticated registry where the "stable" images are built using the `trixie` Suite and would allow Enterprise users who value stability over everything else to download updates from this source instead. Only "current" (`trixie-updates`) and "testing" (`forky`) Suites would have BootC images built and hosted on GitHub.

All of the code will be public. The only hidden element would be that the `stable` release artifact would be uploaded to private hosting instead of the GitHub Container Registry.

### Note on BootC Images

The officially supported appliance VM images are built using [`SpamTagger-Bootc`](/SpamTagger/SpamTagger-BootC), which installs all of the necessary packages into a read-only bootable container image, which is then deployed as a complete artifact during installation and upgrades.

While this document discusses the packages in terms of their Debian suite, this distinction is not particularly relevant to users of the BootC images. The correct APT repository is set up during the build of each image and the package is installed to the root filesystem before it reaches any given appliance. Users of a "stable" BootC image have no option to configure their system to use the `trixie-updates`, or vice versa.

It is theoretically possible for appliances to switch between these streams with a `bootc switch` command, but application compatibility cannot be guaranteed. See the [Version Compatibility](#Version-Compatibility) section below.

### TL;DR

| Branch | Debian Suite | Audience | Purpose | Feature policy | Fix policy | Typical cadence |
|---|---|---|---|---|---|
| current | `<stable>-updates` (currently `trixie-updates`) | Active Development; Community Release | Deliver features on the current Stable Debian base | All new features as soon as they are tested | First to receive all fixes | Weekly updates |
| testing | `<testing>` (currently `forky`) | Nobody except developers | Prepare for the next Debian release | All features from "current" ported when possible | All fixes ported from "current" when possible | As ported from "current"; No targetted cadence |
| stable | `<stable>` (currently `trixie`) | Enterprise Release | Stable application on the current Stable Debian base | Frozen feature set, with few exceptions | Security, critical, and essential fixes | As needed |

## 3. Debian Package Versioning

We publish a few packages for each release, including `st-exim`, `st-mailscanner`, `st-dcc` and the `spamtagger` metapackage.

For third-party applications that we package, we will use the Debian scheme for versions such as `4.100.1-2+trixie` for Exim. This represents `4.100.1` as the upstream Exim version. `2` as our version of that package, including patches or non-application changes (changes to service files, package metadata, etc.). An `trixie` as the debian release.

### `spamtagger` metapackage

Our metapackage is primarily responsible for including the appropriate dependencies, setting up the requires users/groups/directories/services, and providing the PHP and Perl application code.

We will use Semantic Versioning:

- `MAJOR`: incompatible changes as defined by project policy.
- `MINOR`: backward-compatible functionality.
- `PATCH`: backward-compatible bug fixes.

These will differ for each branch.

The officially supported mechanism for appliances is the BootC image, and so APT compatibility doesn't generally matter (ie. a `trixie` appliance with version `2.0.0` could upgrade to a `forky` release with version `1.0.0`) but we will still attempt to keep these versions aligned based on their feature set.

Upon the maturation of a new Debian release, we will increment the `MAJOR` release no matter what just for clarity, but while in `testing` it will maintain the same major version as `current`. As the primary development target, `current` will adopt new versions first. As features are gradually ported to `testing` several versions may be skipped as we catch up with the backlog.

We will borrow from Perl's numbering scheme to disambiguate between `current` and `stable` releases. That is, `current` will receive odd numbered `MINOR` releases and `stable` will receive even numbered `MINOR` releaes.

The `stable` release will likely never see a `MAJOR` version change within that Debian release cycle, but it will see `MINOR` version changes as highly-demanded features are added. 

Higher `MINOR` release always include all of the patches from prior `MINOR` releases. ie. `1.2.0`, includes all of the `1.0.X` patches. 

### Version Compatibility

It should be safe to move from any lower version of packages to any higher version, but not necessarily the opposite. In practice, this means that it should be safe to switch from using the "stable" branch to the "current" branch, but not necessarily the other way arrount.

We will aim to identify compatibility breaks with the `MAJOR` version number which should mean that a downgrade from, for example, "current" version `1.1.0` to "stable" version `1.0.0` should be safe, but we cannot guarantee this. Downgrades across `MAJOR` versions, for example from "current" version `2.1.0` to "stable" version `1.0.0` should be assumed to be impossible without at least reinitializing the database.

While downgrades within a `MAJOR` version may be able to be performed without severe breakage, it should be noted that you will still be losing whatever features and patches where included in the intervening `MINOR` and `PATCH` releases. The lack of a `MAJOR` version change simply means that these features can be safely lost without risking disruption to mail flow or the inability to read or start up the database. An example of this might be a change to an SMTP rejection policy within the Exim configuration file, or an additional UI element exposing a setting which already existed in the older version, but which didn't have a UI configuration option.

### Note on Non-Package Updates

Some quite substantial changes will be made which transcend the SpamTagger versioning system by instead relying on remote configuration files and data feeds which are not baked in to the appliance image. This will include additional SpamC rules, RBL sources, etc. These will provide additional filtering capability which is not tied to a specific version of packages provided by any one of our images. If an upstream project like SpamC adds a new type of rule or systax which is not available for all of our actively maintained versions, we will delay adopting it until it is supported globally.

### GitHub Tags

GitHub Tags are used to prompt new package builds. Because the functional difference for the purpose of the appliance update cycle is the Debian Suite, these tags will include that information:

- `current` packages will be tagged like `v4.100.1+trixie-updates`
- `testing` packages will be tagged like `v4.100.1+forky`
- `stable` packages will be tagged like `v4.100.1+trixie`

The workflows which build the packages will extract the Suite name in order to insert it into the `DEBIAN/control` file. It will check for any existing builds with that version tag and apply a packager version one above the most recent version ie. if `4.100.1-1+trixie-updates` exists in the `Releases` file it will build `4.100.1-2+trixie-updates`. This requires that we delete the existing `4.100.1+trixie-updates` tag (and associated release) and then create a new build with the same tag. This means that we cannot have multiple packager versions of the same release available for download at the same time, but the commit history will still exist and machines will still always update to the latest packager version.

Note that `v` is required as a prefix in order to trigger a new build. This gives us flexibility to have something like `1.2.3-RC1` which can be built and tested locally without causing the CI/CD infrastructure to build new packages, upload to repositories and build new BootC containers for experimental code. The `v` is dropped for the actual debian version as noted with the example in the previous paragraph.

For the `spamtagger` package, since we control the "upstream" version, we should just update the patch level for even the most minor of changes and non-application changes to avoid the need to delete tagged releases.

The DEB file names will comply with Debian's version rules and will be parsable with `dpkg --compare-versions`.

### Miscellaneous Debian Semantics

`testing` builds use will always be labeled as `unstable` within the changelog file. `stable` and `current` builds will be labeled as `unstable` until they reach `1.0.0` and only then will a general release be announced.

As noted, upon graduating the `testing` release to the new `current` release, we will always increment the `MAJOR` version. Within that migration window, the `testing` version will remain at the same `MAJOR` version as the existing `current` and will retain the `unstable` label. Similar to `1.0.0`, the switch to the `stable` label should be paired with the first version with the incremented `MAJOR` version. This should preceed the building of the first BootC image with the new codename target.

## 4. Fixes

In the event of a bug or security fix, the "current" release is given priority. In any issues or announcements, we will cite the impacted version number for each of the three release and detail which releases have been fixed, as of which patch number.

After a patch has been tested for "current" it will next be ported to "stable" and will only be ported to "testing" when convenient. If a security advisory is under embargo, may hold back to coordinate the release of two, or all three fixes at once.

In release notes and change logs, updates will be classified as security fixes, critical/serious bug fixes, general bug fixes (all changes to `Patch` level), features (changes to either `MAJOR` or `MINOR`), runtime/Debian compatibility changes (probably changes to either `MAJOR`, except where we keep the `MAJOR` `testing` version on par with the `MAJOR` `current` version), or packaging-only changes (changes to the `-1` Debian suffix).

## 5. End-of-life

We will not commit to supporting anything other than the current Debian Stable release (via our "current" or "stable" releases) beyond 3 months of our first release on the new Debian Stable base. This will give users a short period to hold back updates or consider switching between the "current" and "stable" release tracks while not missing out on essential fixes.

Migrations to the next "current" or "stable" release based on the next Debian release will be automatic, so no appliance should ever have an actual end-of-life, barring the discontinuation of the project as a whole.

### Holding back updates

If it is desired, users would be able to hold back from any automatic update by performing a `bootc switch` to a different tag.

- Tags with Debian codenames and version suffixes are paired with our active release branch. While `trixie` remains our "current" release base, this means that `spamtagger-current`, `spamtagger-trixie` and `spamtagger-13` tags all point to the same image version.
- The private registry will have `spamtagger-stable` which shares a version the `spamtagger-trixie` and `spamtagger-13` tags within that registry. Those latter tags do not match the same tags in the public GitHub registry because they are built with the `trixie` suite packages instead of the `trixie-updates` packages.
- When the switch to the new Debian base is ready, `spamtagger-current` and `spamtagger-stable` will switch to point to the same image as the `spamtagger-forky` and `spamtagger-14` tags. This will leave any machine using the `spamtagger-trixie` and `spamtagger-13` tags on the same image they were using prior to this switch, while others move on.
- Tags for previous dates and git commits also exist. This means that a user could permanently lock themselves into a precise version and never receive any updates within the same Debian release either. For example `spamtagger-trixie.20261024`, `spamtagger-current.20261024` or `spamtagger-13.20261024` would all permanently point to that tag and `bootc upgrade` would never see a new version to switch to. It goes without saying that this is not supported at all, as you wouldn't be able to receive any patches. 

Appliances which are held back using an alternate BootC tag will not be officially supported and will not received bug and security patches beyond 3 months after the version switch. We may provide additional services for these versions at an additional fee, but it will always be preferred to upgrade to the latest "current" or "stable" release.

Transitions between Debian releases is an ideal time to switch from the "current" track on the outgoing version to the "stable" track on the incoming version since it will guarantee a step forward in the `MAJOR` version and no potential need to fall back any `MINOR` versions in the months and years after the transition. If a user is considering making this track switch, this is one good reason to temporarily defer the upgrade by changing tags. 
