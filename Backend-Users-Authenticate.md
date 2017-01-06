# Authenticate User 
```
/User/Authenticate
```

## Request Types
**POST**

## Parameters
### Required: 
```
sessionToken = [string]
profilePicture = [string]
name = [string]
email = [string]
platform = [string]
```
### Optional:
```
bio = [string]
facebookUserToken = [string] (REQUIRED or googleUserToken)
googleUserToken = [string] (REQUIRED or facebookUserToken)
facebookUser = [string]
```
* _sessionToken should be either Facebook's generated sessionToken or Google's_
_Please see the Authentication Wiki page for more information_
* _Either facebookUserToken or googleUserToken MUST be provided to be used for future authentication._
* _profilePicture is a string that contains a link to a 128x128 icon_
* _Platform will contain the platform we are logging onto as_

##Response
###Example
```
/User/Authenticate?sessionToken=abc&profilePicture=http://ima.ge/128x128&email=protest@change.com&name=Sam&bio=hello&facebookUserToken=abcd
```
###Success:
```
json {
    "success": "Successfully created the user",
    "index": "1"
}
```
* _index represents the index of the created user_
* _This response will only be shown if a new user was created_
```
json {
    "success": "Successfully authenticated the user",
    "index": "1"
}
```
_This response will only be shown if the user exists_
###Failure/Error:
```
json {
    "error": [error message]
}
```

##Errors
Possible errors include,
_The provided sessionToken exists_
```
Invalid request
```
_Information is not provided correctly_
```
SessionToken could not be validate
```
_The provided sessionToken could not be validated_
##Notes
1/1/17: No notes.