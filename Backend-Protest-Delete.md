# Delete
```
/Protest/Delete
```

Deletions are not permanent but will not come up in queries. 

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
sessionToken = [string]
index = [int]
```
_index_ is the protest you are going to delete
_sessionToken_ is used to authenticate the request

##Response
###Example
```
/Protest/Delete?sessionToken=abcdefg&index=5
```

###Success:
```
json {
    "success": "Successfully deleted the protest"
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