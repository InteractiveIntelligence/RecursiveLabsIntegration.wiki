# Table of Contents
* [CIC Configuration](#cic-configuration)
  * [Recursive Labs Config](#hootsuite-config)
  * [Recursive Labs URLs](#hootsuite-urls)

# CIC Configuration

The integration (client addin) requires two server parameters to be set on the CIC server.

## Recursive Labs Config

This server parameter contains general configuration settings for the integration. The parameter names are not case sensitive and all parameters are of type _String_.

* **Agent Email** - Enter a static email address to be associated with the agent party in requests to start Recursive Labs sessions. This address will recieve an email with the host or guest link. Use an unmonitored inbox or invalid address at your domain to functionally disable the email feature for agents. This setting should be blank if _Agent Email From Mailbox_ is _True_.

  _Note: an address is required because Recursive Labs does not support creating sessions without specifying an email address._

* **Agent Email From Mailbox** - Set this to _True_ to use the agent's IMAP or SMTP address as the email address, otherwise leave blank or set to _False_. A setting of _True_ is only valid if users are configured with a mailbox from an IMAP or SMTP provider. Leave this blank or set to _False_ if using _Agent Email_.
* **Guest Email** - Enter a static email address to be associated with the guest party in requests to start Recursive Labs sessions. This address will recieve an email with the host or guest link. Use an unmonitored inbox or invalid address at your domain to functionally disable the email feature. This setting should be blank if using _Guest Email Attribute_.
* **Guest Email Attribute** - Set this to the name of an interaction attribute that will contain the guest's email address to specify that address for the guest's party in requests to start Recursive Labs sessions. Leave this blank if _Guest Email_ is specified.
* **Guest Name** - Set this to a static name to use for guests, such as _Website Guest_. Leave this blank if using _Guest Name Attribute_.
* **Guest Name Attribute** - Set this to the name of an interaction attribute that will contain the guest's display name to specify the display name when the guest joins. This setting should be blank if _Guest Name_ is specified.
* **Authorization** - The authorization token provided by Recursive Labs. This will be used as the value for the _Authorization_ header in requests to the Recursive Labs REST API.
* **Screen Domain** - The screen domain provided by Recursive Labs. This will be used in requests to the Recursive Labs REST API.

The following screenshot shows the Structured Parameter configuration. Note that it depicts values for all keys, which is not a valid configuration (see descriptions above).

[[img/config1.png]]

## Recursive Labs URLs

This structured parameter accepts any number of parameters for the list of URLs. For each URL that should be presented to the agent via the addin, add a parameter. The parameter name will be used as the display text and the parameter value will be used as the URL. Parameters must be of type _String_.

[[img/config2.png]]