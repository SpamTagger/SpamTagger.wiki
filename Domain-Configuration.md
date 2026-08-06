# Configuring a Domain

All domain configuration begins from [Configuration->Domains](https://github.com/SpamTagger/SpamTagger/wiki/Administrator-Interface#domains) in the admin interface. See that link for more detail on all of the available options. This guide will seek to advise on the best configuration for 90% of use cases. Where an option is not discussed, it is probably left as the default.

This guide assumes that you have already completed [installation]() and [system configuration](https://github.com/SpamTagger/SpamTagger/wiki/Domain-Configuration). There is useful advice in those documents to ensure that mail to your domains has the best possible chance of arriving and being filtered as you expect.

## Creating a New Domain

Select `New domain` from the left-hand menu. Then fill in the `Domain name` box. If you would like to create domains in bulk, you can click the `+` next to the `Domain name` box to enter a line-separated list of domains.

If you have previously configured a domain and would like to borrow most or all of its settings then you can select that domain from the `Use default values from` box. Otherwise, it will use the default settings, as defined from the `Domain default settings` page, also in the left menu. If you are going to be creating multiple similar domains, it is recommended that you create the first one individually, complete the configuration, then create the remaining domains in bulk using the settings from the first domain.

Once the domain is created, you can then select it from the left-hand list and step through the configuration wizard as with any other existing domain.

## Configuring an Existing Domain

Select the domain from the left-hand menu. This form functions as a setup wizard by stepping through each of the pages from drop-down menu.

### Removing an Existing Domain

Select `Remove from SpamTagger` in the form's header bar, then confirm deletion.

### General

If you have multiple domains with identical users and settings, they should be defined in the `Aliases` box for the primary domain. This will allow for cross-domain [aliases](https://github.com/SpamTagger/SpamTagger/wiki/Email-Aliases) which will allow a user to set preferences and manage quarantined mails for all of their addresses at once.

The remaining settings on this page let you override the settings from Configuration->General Settings->Defaults for this specific domain.

### Delivery

This page defines the final delivery destination for inbound email not placed a quarantine.

It is best to set this to one or more hostnames in order to provide more stable migrations of IP addresses. If you are using an email hosting provider which provides a hostname with an MX record but no A record, you can select the 'Use MX resolution' option. This is uncommon.

The 'Destination port' should almost always be 25, unless you have specifically configured your SMTP server to listen on a non-standard port.

If you have multiple production servers, it is recommended that you select 'loadbalancing' mode. If you have one primary server with one or more others as a backup you can instead use 'failover'.

### Address Verification

This page is **critical** and has more complete context and advice [here](https://github.com/SpamTagger/SpamTagger/wiki/Administrator-Interface#address-verification).

Follow the instructions on that page and ensure that the tests work, otherwise it could mean that your machine will do one of the following:

* Reject valid mail
* Accept invalid mail for filtering only to reject it upon delivery, sending out abusive bounce messages (backscatter).
* Accept invalid mail for filtering to then be delivered to a catch-all address on the back-end. If such a catch-all address exists and you use SMTP verification, this will happen regardless.

### Preferences

This page overrides defines the default behaviours and preferences for user users which will be used unless and until that user logs in to the user interface and overwrites them.

`Group user's quarantines` allows for the use of [aliases](https://github.com/SpamTagger/SpamTagger/wiki/Email-Aliases). If enabled, user and admins can assign aliases, otherwise neither can.

If you set a `Default summary recipient` to a specific administrator mailbox, then they will receive all quarantine reports for all users. You could then individually give users control of their own mailboxes from Management->Users. If you leave this blank, users will receive their own quarantine reports unless the recipient address is overridden from Management->Users.

You will want to set the `Action on spam` to `Tag` if you would like your back-end server to handle the storage of spam messages, for example by routing them to Junk folders with a filtering rule for the Subject tags. Otherwise, `Quarantine` should be treated as the default, in which case spam items will be stored by the SpamTagger server and users will have the ability to review and release the summary reports or from the quarantine of the use interface before they arrive at the back-end mail server. The `Drop` action will discard all messages suspected to be spam and they will not be recoverable, so it is not recommended.

### Authentication

Settings on this page will provide a mechanism for users to access the user interface at any time to change rules and preferences, or to manage their quarantine. It is generally simplest if you use the same authentication method that your users are accustomed to to access their (web)mail clients so that it is clear which username and password is required.

If you don't set up an authentication method, users will still be able to log in without a password by clicking a link in one of their recent summary reports.

### Filtering

Settings here take precedence over the default filtering behaviours when the recipient domain is known. Note that it cannot override preferences for most Configuration->SMTP filtering options, since the recipient domain is often not known yet when rejecting based on IP, etc. You can find some general [filtering recommendations here](https://github.com/SpamTagger/SpamTagger/wiki/Filtering-Recommendations).

We try to maintain optimal default settings here. The only option which some might quibble about is whether or not to 'Allow newsletters by default'. This depends on the nature of the mail that your domain typically sees.

You must allow each type of address list from Configuration->Anti-Spam before they can be enabled for a specific domain. When allowed from the domain, all users are allowed to create their own address rules and you can create rules to apply to all recipients at this domain here.

### Outgoing Relay

These settings will allow your users, or your back-end mail server, to use SpamTagger to send outgoing mail. If you have reliable IPs for your back-end server with a long history with a good reputation, it may be better to not use this. Future reputation damage to SpamTagger machine for outgoing mail can hurt the deliverability of incoming mail.

If you do wish to use SpamTagger as the outgoing relay, the limitations from Configuration->SMTP->Connection Control/Resources Control can help to mitigate potentially malicious outgoing mail behaviour. See [these](https://github.com/SpamTagger/SpamTagger/wiki/Using-Mailcleaner-as-an-Outgoing-Relay) [guides](https://github.com/SpamTagger/SpamTagger/wiki/Outgoing-Relay-Deliverability-Tips) for more advice on setting up outgoing relaying and ensuring it stays reliable.

### Templates

These settings control which set of themes and templates to display to users of this domain for the WebUI and system emails. There is more information on creating custom templates [here](https://github.com/SpamTagger/SpamTagger/wiki/Web-UI-Templates-and-Theming).

## Ready to Roll!

The minimum required to ensure that you will be able to receive mail via SpamTagger is to ensure that the Delivery and Address Verification tests work successfully. Everything else can generally be tweaked later, but could involve some headache if you, for example, change how addresses get mapped to user quarantines and end up with additional quarantines that cannot be authenticated.

If you are ready to flip the switch, you will just need to update the MX records for your domain. These are DNS records, typically configured at your registrar, or on your own nameservers which indicate where mail to your domain should be routed. It is recommended that you change it to the hostname of your SpamTagger machine(s). If you have multiple SpamTagger machines, you can either set it to a hostname with multiple A records, or add multiple MX records each pointed to a unique hostname or IP. It is recommended that you set the same priority for each MX record to ensure an equal load balance. It is also recommended that you do **not** include additional servers, especially your back-end mail server, as additional MX records. Many spammers will intentionally target the lowest priority MX record since it is the least likely to be protected.

DNS records have a time to live (TTL) which means that other mail servers will continue to send to the previously configured MX records until records in their local cache reach the TTL time and it checks again to see if the directions have changed. Many services will check much more frequently than your TTL, but not all mail can be guaranteed to have switched over until the TTL time has elapsed. You may still wish to take the old MX machine offline or block traffic to it to force any continued traffic to that destination to be queued instead of using the the old route.