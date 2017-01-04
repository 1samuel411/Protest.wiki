# Set Icon
```
/User/SetIcon
```

## Request Types
**POST**

## Parameters
### Required: 
```
sessionToken = [string]
profileIcon = [image]
```

##Response
###Example
```
/User/SetIcon?sessionToken=abcdefg&profileIcon=[img]
```

###Success:
```
json {
    "success": "Successfully updated icon"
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
1/1/17: No notes.