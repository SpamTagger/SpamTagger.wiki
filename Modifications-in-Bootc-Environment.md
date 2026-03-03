Historically, MailCleaner was open to a fault. It was possible for admins to alter every aspect of the system, including modifying source files in place which would often lead to updates being blocked until those modifications were reverted. In order to prevent this (and to provide [additional benefits](https://github.com/orgs/SpamTagger/discussions/3)) SpamTagger has adopted the use of immutable [Bootc](https://github.com/bootc-dev/bootc) images to distribute SpamTagger appliances. This makes the SpamTagger source directory part of a read-only filesystem layer and alternate methods are needed to apply custom functionality.

## ClamAV

You can override the default configuration file (`/usr/spamtagger/etc/clamav/{clamd,clamspamd,freshclam,fangfrisch}.conf`) with your own version in (`/etc/spamtagger/etc/clamav/{clamd,clamspamd,freshclam,fangfrisch}.conf`). You can also append additional options to each of these files with `/etc/spamtagger/etc/clamav/{clamd,clamspamd,freshclam,fangfrisch}.options`. Noteable additions are:

* `AlertOLE2Macros yes` (`clamd.options`) - Flag Microsoft Office files with Macros enabled.
* `AlertBrokenExecutables yes` (`clamd.options`) - Flag executables which shouldn't function.
* `AlertEncrypted` (`clamd.options`) - Flag any encrypted files.
* `AlertEncryptedArchive` (`clamd.options`) - Flag only encrypted archive files.
* `AlertEncryptedDoc` (`clamd.options`) - Flag only encrypted Microsoft Documents files.
* `AlertExceedsMax yes` (`clamd.options`) - Flag attachments which exceed scan limit instead of skipping.
* `AlertPhishingCloak` (`clamspamd.options`) - Flag cloaked URLs.
* `AlertPhishingSSLMismatch` (`clamspamd.options`) - Flag URLs with bad SSL certificates.
* `Debug` (all) - Enable Debugging logs.

## Cron

The SpamTagger `cron` tasks are located in the writable `/etc/cron.d` directory, but the file is applied using `systemd-tmpfiles` so they will be overwritten on upgrade. You can still create your own custom `cron` tasks in any other file in the `/etc/cron*` directories.

## Custom Exim Templates

There is a [dedicated document](https://github.com/SpamTagger/SpamTagger/wiki/Custom-Exim-Templates) discussing custom Exim configuration.

## Custom Web and Summary Templates

There is a [dedicated document](https://github.com/SpamTagger/SpamTagger/wiki/Web-UI-Templates---Theming) discussing custom web and summary templates.
