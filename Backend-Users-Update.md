# Update User 
```
/User/Update
```

## Request Types
**POST**

## Parameters
### Required: 
```
sessionToken = [string]
```
### Optional:
```
profilePicture = [string]
email = [string]
name = [string]
bio = [string]
snapchatUser = [string]
facebookUser = [string]
instagramUser = [string]
twitterUser = [string]
notifyLikesComments = [bool]
notifyFollowers = [bool]
notifyFollowing = [bool]
```
* _sessionToken is required to authorize the Update and find the User._
_Please see the Authentication Wiki page for more information_

* _profilePicture is a string that contains a link to a 128x128 icon_

##Response
###Example
```
/User/Update?index=0
```
```
/User/Update?sessionToken=abcdefg
```
###Success:
```
json {
    "success": "Successfully updated the user"
}
```
###Failure/Error:
```
json {
    "error": [error message]
}
```

##Errors
Possible errors include,
```
SessionToken does not exist
```
_No user with the provided *sessionToken* could be found_
```
Invalid request
```
_None of the parameters could be found_
```
No values set
```
_No values of the optional values have been set_

##Notes
12/30/16: No notes.