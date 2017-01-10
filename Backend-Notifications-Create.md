# Notify User
```
/Notifications/Create
```

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
fromIndex = [integer]
index = [integer]
body = [string]
type = [NotificationType ("Follow", "Protest")]
```
* _fromIndex is used to identify who sent the notification_
* _index is is used to find a user by their id_
* _body will be what this notification contains_

##Response
###Example
```
/Notifications/Create?index=0&body=Hello
```
###Success:
```
json {
    "success": "Sent notification"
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
Index does not exist
```
_No user with the provided *index* could be found_
```
Index could not be parsed into a string
```
_*index* is not provided as an integer_

##Notes
12/29/16: No notes.