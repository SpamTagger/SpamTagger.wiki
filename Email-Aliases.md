# Configuring Email Aliases

In SpamTagger, an email alias specifically refers to multiple unique email addresses which share a single set of settings and a single quarantine.

The primary reasons to do this is to have each user receive only one quarantine report and to be able to manage the quarantined items for all addresses from a single login session. Historically, with MailCleaner, the quarantine count was used for billing purposes, so ensuring that you don't have unnecessary duplicates was cost effective.

## Admin Configuration

The very first step to enable aliases is to ensure that they are allowed for the selected domain with Configuration->Domains->Preferences->Group user's quarantines.

### Automatic Alias Mapping with LDAP

If you select LDAP as the Configuration->Domains->Authentication method, then email addresses which are associated with the same primary 'User attribute' will automatically get assigned to the quarantine for that account. For Exchange, this is typically more than one 'proxyAddress' associated with a single 'sAMAccountName'. For other systems this is often more than one 'mail' address associated with a single 'user'. 

### Manually Alias Mapping

You can manually map 'Address Groups' via Management->Users by searching by 'user' selecting the user which is to be the primary account, then selecting 'Addresses group' from the drop-down and adding any addresses which should share the primary account's quarantine.

## User Configuration

When a user is logged in, they will be able to request that an alias be created from Configuration->Address Group. When they do so, a confirmation email will be sent with a link to verify that the address does actually belong to them.

## Cross-Domain Aliases

It is possible to have addresses from different domains map to a single quarantine, but those domains must also be aliases of one another. From Configuration->Domains->[select primary domain]->General, the alias domains must appear within the 'Aliases' box. This will cause them to have identical settings. This allows for automatic LDAP aliases as well manually mapping aliases across the different domains. It can also perform additional automatic aliasing of identical users if the quarantines are simply mapped to the base username via the Authentication method (ie. a 'Username modifier' without the domain) such that 'user@domain1.com` and 'user@domain2.com' both get mapped to the 'user' quarantine.