# Report
```
/User/Report
```

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
index = [int]
reason = [string]
```

##Response
###Example
```
/User/SetIcon?index=2&reason=Rude
```

###Success:
```
json {
    "success": "Successfully reported user",
    "index": 1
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
Index could not be parsed
```
_Index was not inputted correctly_
```
Index does not exist
```
_No user with the provided *index* could be found_
```
Internal error
```

##Notes
1/1/17: No notes.