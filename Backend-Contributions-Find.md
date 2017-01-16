# Finds contributions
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

##Response
###Example
```
/Contributions/Add?index=1,2,3
```

###Success:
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
Invalid request
```
_Data is missing from the request or is not formatted correctly_

##Notes
1/14/17: No notes.