# Deletes a Contribution
```
/Contributions/Delete
```

* Deletes the selected contribution

## Request Types
**POST**

## Parameters
### Required: 
```
index = [int]
sessionToken = [string]
```
_sessionToken_ is used to authenticate the deletion.

## Response
### Example
```
/Contributions/Delete?index=1&sessionToken=abcd
```

### Success:
```
json {
    "success": "Successfully deleted"
}
```
### Failure/Error:
```
json {
    "error": [error message]
}
```

## Errors
Possible errors include,
```
SessionToken does not exist
```
_No user with the provided *sessionToken* could be found_
```
Invalid request
```
_Data is missing from the request or is not formatted correctly_

## Notes
1/14/17: No notes.