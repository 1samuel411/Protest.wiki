# Adds a Contribution
```
/Contributions/Add
```

* Adds 1 to the count of currentContributions

## Request Types
**POST**

## Parameters
### Required: 
```
index = [int]
sessionToken = [string]
```
_sessionToken_ is used to authenticate the creation.

## Response
### Example
```
/Contributions/Add?index=1&sessionToken=abcd
```

### Success:
```
json {
    "success": "Successfully contributed"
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