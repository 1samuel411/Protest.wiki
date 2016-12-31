# Create User 
```
/User/Create
```

## Request Types
**POST**

## Parameters
### Required: 
```
sessionToken = [string]
lastLogin = [string]
profilePicture = [string]
name = [string]
email = [string]
bio = [string]
```
### Optional:
```
facebookSessionToken = [string]
googleSessionToken = [string]
facebookUser = [string]
```
* _lastLogin_ should be the login type. For example, "facebook", or "google"
* _sessionToken should be either Facebook's generated sessionToken or Google's_
_Please see the Authentication Wiki page for more information_
* _Either facebookSessionToken or googleSessionToken MUST be provided to be used for future authentication._
* _profilePicture is a string that contains a link to a 128x128 icon_

##Response
###Example
```
/User/Create?sessionToken=abc&profilePicture=http://ima.ge/128x128&email=protest@change.com&name=Sam&bio=hello&facebookSessionToken=abcd
```
###Success:
```
json {
    "success": "Successfully created the user",
    "index": "1"
}
```
_index represents the index of the created user_
###Failure/Error:
```
json {
    "error": [error message]
}
```

##Errors
Possible errors include,
```
SessionToken already exists
```
_The provided sessionToken exists_
```
Invalid request
```
_Information is not provided correctly_
##Notes
12/30/16: No notes.