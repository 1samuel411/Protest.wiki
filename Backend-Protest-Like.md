# Like
```
/Protest/Like
```

If you are currently liking the Protest, it'll automatically unlike it.

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
sessionToken = [string]
index = [int]
```
_index_ is the protest you are going to follow
_sessionToken_ is used to authenticate the request

##Response
###Example
```
/Protest/Like?sessionToken=abcdefg&index=5
```

###Success:
```
json {
    "success": "Successfully liked the protest"
}
```
```
json {
    "success": "Successfully unliked the protest"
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
_No Protest with the provided *index* could be found_
```
Index could not be parsed
```
_index is not a number_

##Notes
1/13/17: No notes.