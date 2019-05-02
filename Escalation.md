# Mondragon Outline an escalation chain for each service in my dependency diagram

## Escalation: Postgres Server

## Impact: Users cannot purchase items because their account profiles cannot be accessed

## Priority: High

## SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages vendor and SOC/NOC gets other relevant teams out of bed to join a conference call

Escalation: Apache on Postgress

Impact: The database will not be able to interface with HTTPD

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: Postgres

Impact: The postgres server will not function properly

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: HTTPD

Impact: System will not render web pages properly

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: Network connection to Django Server

Impact: The connection between the user’s account profile and the shopping cart will not allow for online purchases

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages vendor and SOC/NOC gets other relevant teams out of bed to join a conference call

Escalation: Django Server

Impact: Users cannot purchase items because the online shopping cart cannot be accessed

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages vendor and SOC/NOC gets other relevant teams out of bed to join a conference call

Escalation: Apache on Django

Impact: The database will not be able to interface with HTTPD

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: Django

Impact: The django server will not function properly

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: HTTPD

Impact: System will not render web pages properly

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: Network connection to Postgres Server

Impact: The connection between the user’s shopping cart and their account profile will not allow for online purchases

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages vendor and SOC/NOC gets other relevant teams out of bed to join a conference call

Escalation: LDAP Server

Impact: Users cannot log into computers or company websites

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages vendor and SOC/NOC gets other relevant teams out of bed to join a conference call

Escalation: LDAP

Impact: The LDAP server will not function properly

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: HTTPD

Impact: System will not render web pages properly

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

 Escalation: Clients

Impact: Users cannot authenticate into the network or access company resources

Priority: Medium

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: LDAP Client

Impact: The LDAP client will not allow for authentication into the network

Priority: Medium

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: NFS Client

Impact: The NFS client will not allow for users to access company resources

Priority: Medium

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: UBUNTU Client

Impact: The UBUNTU OS does not function properly

Priority: Medium

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages in-house programmers (10 - 20 minutes) -> SOC/NOC gets other relevant teams out of bed to join a conference call with vendor

Escalation: NFS Server

Impact: Users cannot access company resources

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages vendor and SOC/NOC gets other relevant teams out of bed to join a conference call

Escalation: NFS

Impact: The NFS Server will not allow for users to access company resources

Priority: High

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> SE team engages vendor and SOC/NOC gets other relevant teams out of bed to join a conference call

Escalation: Rsyslog Server

Impact: Network servers are dependent on the Rsyslog server. If the Rsyslog server does not function, the network will not function

Priority: Critical

SOC/NOC: reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 15 minutes) -> SE team engages vendor and SOC/NOC gets other relevant teams out of bed to join a conference call