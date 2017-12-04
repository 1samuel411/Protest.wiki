# Create a Chat
```
/Chat/Create
```

## Request Types
**POST**

## Parameters
### Required: 
```
sessionToken = string
body = string
protest = int
```
_sessionToken_ is used to validate the request.

## Response
### Example
```
/Chat/Create?sessionToken=abc&body=hello&protest=17
```

### Success:
```
json {
    "success":"Successfully sent message"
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
SessionToken invalid
```
_sessionToken could not be authenticated_
```
Invalid request
```
_Data is missing from the request or is not formatted correctly_

## Notes
1/17/17: No notes.