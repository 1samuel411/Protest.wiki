# Follow
```
/User/Follow
```

If you are currently following the user, it'll automatically unfollow them.

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
sessionToken = [string]
index = [int]
```
_index_ is the user you are going to follow

##Response
###Example
```
/User/Follow?sessionToken=abcdefg&index=5
```

###Success:
```
json {
    "success": "Successfully followed user"
}
```
```
json {
    "success": "Successfully unfollowed user"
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
Index does not exist
```
_No user with the provided *index* could be found_
```
Index could not be parsed
```
_index is not a number_
```
Cannot follow yourself
```

##Notes
1/1/17: No notes.