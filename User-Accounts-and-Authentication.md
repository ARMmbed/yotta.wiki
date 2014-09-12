##Authentication in Yotta
Yotta requires users to be authenticated in two circumstances:

 1. When using `yotta publish` to publish a new version of a module to the yotta registry, yotta needs to ensure you have permission to publish the current module
 2. When pulling module dependencies that have been specified as github URLs, yotta asks you to authenticate with GitHub to get you a GitHub API access token that can be used to download modules (including modules in private repositories that you have access to).

In both cases yotta uses a third party OAuth2 provider to verify your identity, if you are attempting to publish then this can be any supported provider, but if you need to access modules from GitHub then you must log in with GitHub.

Yotta uses email addresses as users' identities – so we only recognise email addresses that trusted providers have verified by sending email.

##Example Scenarios
We need to support (or provide error messages for) the following scenarios without unexpected behaviour:

### Log in with mbed then GitHub on the same computer with the same email address

### Log in with mbed then Github (different email) on the same computer

### Log in with mbed on two different computers

### Log in with mbed, then Github with the same email on a different computer

### Log in with Github, then mbed on the same computer with the same email address

### Log in with Github, then mbed on the same computer with different email addresses

### Log in with Github, on two different computers

### Log in with Github, then mbed with the same email on a different computer










