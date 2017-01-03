# Find Users
```
/User/FindUsers
```

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
index = [integer[]]
OR
name = [string]
```

##Response
###Example
```
/User/Find?index=0
```
```
/User/Find?name=someonesName
```
###Success:
```
json {
  "users:" [
  {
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
  },
  {...
  },
  {...
  },
  ]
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
_No users with the provided *index* could be found_
```
Index could not be parsed into a string
```
_*index* is not provided as an integer_
```
Invalid request
```
_No *index* or *sessionToken* input could be found_

##Notes
12/29/16: No notes.