# Create a Contribution
```
/Contributions/Create
```

## Request Types
**POST**

## Parameters
### Required: 
```
name = [string]
amountNeeded = [int]
protest = [int]
sessionToken = [string]
```
_sessionToken_ is used to authenticate the creation.

## Response
### Example
```
/Contributions/Create?name=tables&amountNeeded=5&protest=17&sessionToken=abcdef
```

### Success:
```
json {
    "success": "Successfully created contribution"
    "index": 1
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