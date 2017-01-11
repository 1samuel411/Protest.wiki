# Get Notifications
```
/Notifications/GetNotifications
```

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
userIndexes[] = [int]
```
* _userIndexes is the users we are following_

##Response
###Example
```
/Notifications/GetNotifications?userIndexes=1,3,5
```
###Success:
```
json {
    "notifications" [{
       "id": 5,
       "userIndex": 2,
       "targetIndex": 3,
       "text": "John is following Jane",
       "type": "Follow"
     }]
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
Internal error
```

##Notes
12/29/16: No notes.