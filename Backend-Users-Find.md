# Find User 
```
/users
```

## Request Types
**GET** | **POST** | **DELETE** | **PUT**

## Paramaters
### Required: 
```
id = [integer]
```
### Optional:
```
sessionKey = [string]
```

##Response
###Success:
```
json {
    "id": 0,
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

##Notes
12/29/16: No notes.