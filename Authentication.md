#Authentication

##Vocabulary
* _sessionToken is used for authentication and is always changed upon login_
* _facebookSessionToken is not really a session token but rather the userId for that user. This id is static and unique from facebook_
* _googleSessionToken similar to the facebookSessionToken however this is a userId given to us from google_

##How it works
###SessionToken
Upon logging in a _sessionToken_ is generated from either Facebook or Google. This is a key that changes upon login as well and has an expiration date with it. In the case of Facebook it is usually 60 days, meaning if the user doesn't log in within 60 days the _sessionToken_ will then become invalid.

The _sessionToken_ is used to validate the user and is checked against Facebook or Google's server.

###FacebookSessionToken
The _facebookSessionToken_ is used along side with the _sessionToken_ to authenticate the user. Using their API we can check if the _sessionToken_ matches with the _facebookSessionToken_ (user id) for our application.

###GoogleSessionToken
_Google is currently still WIP and I have to still do more research to understand how they work but I'm assuming it is similar, if not the same, as Facebook's_

###Logging in with saved credentials
The credentials saved on the user's device is the _sessionToken_. When the Authenticate function is called in the backend a new _sessionToken_ is generated and refreshes the expiration date for it from the 3rd party authentication service (Facebook or Google). The new _sessionToken_ is then returned and saved again on the User's device.

##What if a User manages to get the User ID (_facebookSessionToken_ or _facebookSessionToken_) for a specific user, could they then act as that user?
No, the _sessionToken_ will be used for authentication and it changes upon login as well. 