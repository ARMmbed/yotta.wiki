##Authentication in Yotta
Yotta requires users to be authenticated in two circumstances:

 1. When using `yotta publish` to publish a new version of a module to the yotta registry, yotta needs to ensure you have permission to publish the current module
 2. When pulling module dependencies that have been specified as github URLs, yotta asks you to authenticate with GitHub to get you a GitHub API access token that can be used to download modules (including modules in private repositories that you have access to).

In both cases yotta uses a third party OAuth2 provider to verify your identity, if you are attempting to publish then this can be any supported provider, but if you need to access modules from GitHub then you must log in with GitHub.

Yotta uses email addresses as users' identities – so we only recognise email addresses that trusted providers have verified by sending email.

## Authenticating Actions
### Pushing
If the user has any verified emails on their account that match any email addresses allowed to publish the package then permission is granted.

### Github
Any valid github login that gives yotta permission, the yotta registry then forwards the access token to the requesting client.

##Example Scenarios
We need to support (or provide error messages for) the following scenarios without unexpected behaviour:

#### Log in with mbed then GitHub on the same computer with the same email address
The accounts are merged, and any new verified email addresses from the 

#### Log in with mbed then Github (different email) on the same computer
This case should report an error to the user in the browser, telling the user their existing email addresses, and explaining that the github account needs to have the same email (or they could logout).

#### Log in with mbed on two different computers

#### Log in with mbed, then Github with the same email on a different computer

#### Log in with Github, then mbed on the same computer with the same email address

#### Log in with Github, then mbed on the same computer with different email addresses

#### Log in with Github, on two different computers

#### Log in with Github, then mbed with the same email on a different computer

#### Two users log in with mbed with different emails A and B, then bot log into Github with emails A and B




