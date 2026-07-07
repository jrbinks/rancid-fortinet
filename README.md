# rancid-fortigate

# What This Is

A variant of the module for rancid (https://www.shrubbery.net/rancid/) with
improved support for Fortinet FortiOS devices.

The most significant change at this point is that this version permits ssh
login with a private key.

While much of the autoenable/etc code remains for consistency, FortiOS does
not have this concept so attempting to use related options will not be useful.

## Installation Requirements

rancid 3.x

## Installation Instructions

Since rancid already includes `fnlogin.in` and `fortigate.pm.in`, these should just be
drop-in replacements for those in the source, which can then be built according
to the normal process you would use.

We may also include built versions here (`fnlogin` and `fortigate.pm`) here,
but paths etc inside them may need adjusting for your environment.

For the built versions:

- Copy `fnlogin` into your rancid bin directory (ie, `/usr/local/rancid/bin` or similar)
- Copy `fortigate.pm` into your rancid lib directory (ie, `/usr/local/rancid/lib/rancid` or similar)

`rancid.types.base` probably already features lines like:

```
# Fortinet Fortigate firewall
# Normal or FULL (with defaults) configuration
fortigate;script;rancid -t fortigate
fortigate;login;fnlogin
fortigate;timeout;90
fortigate;module;fortigate
fortigate;inloop;fortigate::inloop
fortigate;command;fortigate::GetSystem;get system status
fortigate;command;fortigate::GetConf;show
#
fortigate-full;script;rancid -t fortigate-full
fortigate-full;login;fnlogin
fortigate-full;timeout;90
fortigate-full;module;fortigate
fortigate-full;inloop;fortigate::inloop
fortigate-full;command;fortigate::GetSystem;get system status
fortigate-full;command;fortigate::GetConf;show full-configuration
```

These may be enhanced in future as development continues.

There is some suggestion that rather than requiring a specific `fnlogin`,
that traditional `clogin` will work to, albeit you may need to provide
a setting for the prompt in `.cloginrc`.  I have not closely investigated
this yet, feedback welcome from those who may have.

Add clauses to your `.cloginrc`, something like the following to use
an ssh key:

```
add user 10.0.0.1 rancid
add password 10.0.0.1 {PLACEHOLDER-NOTUSED}
add identity 10.0.0.1 {~/.ssh/id_rancid_remote}
add method 10.0.0.1 ssh
add cyphertype 10.0.0.1 {aes128-ctr}
```

Note 7.2+ may require aes256-gcm@openssh.com rather than aes256-ctr.

While it may be tempting to have rancid connect as a user which is in an
account profile which has read-only access to all features, unfortunately that
user will be unable to see certain parts of the config, particularly no other
users in `config system admin` and `config system api-user`, and also settings
such as those in `config system automation-action` and `config system
automation-stich`.  In order to have rancid obtain a full copy of the
config including these things, the user must be a member of the 
`super_admin` profile (which gives them read-write access).  In this event,
ensure you protect the ssh key by all the usual sorts of means that you
might employ for automated processes using highly priviliged accounts, and
limit access to the account on the Fortigate.

If Fortinet ever change this, let me (and the whole rancid/oxidized/reddit/etc
communities) know.

Hence:

```
config system admin
    edit "rancid"
        set trusthost1 10.0.1.1 255.255.255.255
        set accprofile "super_admin"
        set ssh-public-key1 "ssh-ed25519 AAAAC.......STLS/1"
        next
    end
```

inserting the text from the `.pub` part of the keypair.

## Compatibility

Tested with various Fortigate models.

To be investigated with Fortimanager and Fortianalyzer.

## Official Status

Not official.  Ideally these changes would be merged back into the rancid
distribution.

## Hints And Notes

At this time I have not attempted to fix or regularise the inconsistent
use of tabs and spaces.

