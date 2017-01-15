# Set Icon
```
/Tools/SetIcon
```

## Request Types
**POST**

## Parameters
### Required: 
```
sessionToken = [string]
profileIcon = [image]
```
_sessionToken_ is used to authenticate the send.

##Response
###Example
```
/Tools/SetIcon?sessionToken=abcdefg&profileIcon=[img]
```

###Success:
```
json {
    "success": "Successfully updated icon"
    "url": "http://storage.com/128x128.png"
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
Internal upload error
```
_The upload process failed. Please contact me._

##Notes
1/14/17: No notes.