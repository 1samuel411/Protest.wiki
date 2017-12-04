# Finds Contributions
```
/Contributions/Find
```

## Request Types
**POST**

## Parameters
### Required: 
```
index = [int[]]
```

## Response
### Example
```
/Contributions/Find?index=1,2,3
```

### Success:
```
json {
    "contributions" [
    {
        "name":"Tables",
        "amountNeeded":5,
        "currentAmount":2,
        "protest":17
    },
    {...
    },
    {...
    } ]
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
Invalid request
```
_Data is missing from the request or is not formatted correctly_

## Notes
1/14/17: No notes.