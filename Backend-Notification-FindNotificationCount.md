# Find Notifications Count
```
/Notifications/FindNotificationCount
```

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
index = [int array]
protestIndex = [int array]
```
* _protestIndex is the protests we are interested in (Created)_
* _index is the users we are following. Seperated by commas_

## Response
### Example
```
/Notifications/FindNotificationCount?indexes=1,3,5&protestIndex=17,4
```
### Success:
```
json {
    "success": "Successfully got the count",
    "index": 13
}
```
* _index contains the count_
### Failure/Error:
```
json {
    "error": [error message]
}
```

## Errors
Possible errors include,
```
Internal error
```
```
Invalid request
```

## Notes
12/29/16: No notes.