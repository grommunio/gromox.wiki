# Definition

"Domain aliases" refers to a kind of substitution "rule" (but which is extern to any user-configurable "Inbox rules") that rewrites SMTP Envelope Addresses at an early stage in the mail reception. In this process, the domain part of the e-mail address is replaced by a new value, leaving the local part of the address unmodified. Effectively, _all_ users within that domain are aliased, and this rewrite is perhaps even performed ahead of _any_ checks regarding the existence (and hence deliverability) of any given user.

 aa@company.com -> aa@companyholdingsinc.com, bb@comapny.com -> bb@companyholdingsinc.com, etc.

# Existing solutions

In larger environments, there may often be an LDAP server which acts as an authoritative database of available users. It is accepted standard practice with both ActiveDirectory and the OpenLDAP RFC2307bis schema that alias functionality is represented not by adding one attribute for a domain alias somewhere, but by adding an alias to every user object that is part of that e-mail domain. Indeed this means that, if one has 60000 user objects and wishes to add one domain alias, the LDAP tree will, as a whole, grow by 60000 attributes.

# Setup

Even though grammm/Gromox is not dependent upon an LDAP server, the data model imposed by these LDAP environments made us design the groupware software to operate in like fashion, i.e. there is no concept of domain aliases, just user aliases.

To effectively set up a domain alias in grammm/Gromox, these steps are needed:

1. The alias domain needs to be added to gramm as a domain in the Administration Web Interface. The domain list is the ultimate database of target domains that the MTA (usually Postfix) will be made to accept.

2. Define aliases on the _existing_ user objects you already have. It does not matter whether a user object is under one domain or another, but you need not duplicate any user. Of course, if you synchronize users from an LDAP tree, naturally you set up the aliases in the LDAP tree rather than manually through the web interface.