# Find Notifications
```
/Notifications/FindNotifications
```

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
index = [int array]
protestIndex = [int array]
searchString = [string]
```
* _protestIndex is the protests we are interested in. Separated by commas_
* _index is the users we are following. Separated by commas_
* _searchString is used to search for notifications with the given text_

## Response
### Example
```
/Notifications/FindNotifications?indexes=1,3,5&protestIndex=12,4&searchIndex=Jane
```
### Success:
```
json {
    "notifications" [{
       "id": 5,
       "userIndex": 2,
       "targetIndex": 3,
       "text": "John is following Jane",
       "type": "Follow",
       "picture": "http://picture.com/pic.png/"
     }]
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
Internal error
```
```
Invalid request
```

## Notes
12/29/16: No notes.