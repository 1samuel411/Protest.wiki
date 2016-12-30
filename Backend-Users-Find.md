# Find User 
```
/User/Find
```

## Request Types
**GET**

## Parameters
### Required: 
```
index = [integer]
```
### Optional:
```
sessionToken = [string]
```
_sessionToken is optional and is used to find a user by their key and to make any POST requests_

##Response
###Example
```
/User/Find?index=0
```
```
/User/Find?sessionToken=abcdefg
```
###Success:
```
json {
    "index": 0,
    "sessionToken": hidden,
    "facebookUserToken": hidden,
    "googleUserToken": hidden,
    "email": hidden,
    "name": John Appleseed,
    "bio": Information about the user,
    "protestsAttended": [ 
        { "id": 2 }, 
        { "id": 5 }
    ],
    "protestsCreated": [ 
        { "id": 1 }, 
        { "id": 2 }
    ],
    "followers": [ 
        { "id": 0 }, 
        { "id": 9 }
    ],
    "following": [ 
        { "id": 4 }, 
        { "id": 8 }
    ],
    "facebookUser": johnappleseed_facebook_9,
    "snapchatUser": john_snapchat,
    "instagramUser": john_instagram,
    "twitterUser": john_twitter,
    "notifyLikesComments": false,
    "notifyFollowers": true,
    "notifyFollowing": true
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
Index does not exist
```
```
Index could not be parsed into a string
```
```
SessionToken does not exist
```

##Notes
12/29/16: No notes.