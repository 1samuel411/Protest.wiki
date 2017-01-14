# Going
```
/Protest/Going
```

If you are currently going to the Protest, it'll automatically ungo to it.

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
sessionToken = [string]
index = [int]
```
_index_ is the protest you are going to
_sessionToken_ is used to authenticate the request

##Response
###Example
```
/Protest/Going?sessionToken=abcdefg&index=5
```

###Success:
```
json {
    "success": "Successfully going to the protest"
}
```
```
json {
    "success": "Successfully unwent to the protest"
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