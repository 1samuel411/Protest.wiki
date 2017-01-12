# Find a Protest
```
/Protest/Find
```

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
index [int]
```
* _Index is the Protest index_

##Response
###Example
```
/Protest/Find?index=0
```
###Success:
```
json {
    "index":1,
    "protestPicture":"http://picture.com/128x128.png",
    "name":"Our name",
    "description":"Our description text",
    "location":"Address, State, Country",
    "date":"1.1.17.4.5.3",
    "time":"1.1.5.4.5.3",
    "donationsEmail":"email@email.com",
    "donationCurrent":0,
    "donationTarget":14.95,
    "likes": [
    { 1 },
    { 2 },
    { 3 }
    ],
    "going": [
    { 1 },
    { 2 },
    { 3 }
    ],
    "contributions": [
    { 1 },
    { 2 },
    { 3 }
    ],
    "chats": [
    { 1 },
    { 2 },
    { 3 }
    ],
    "userCreated": 5,
    "latitude": 66.6666,
    "longitude": 99.9999,
    "active": true
}
```
_time is the time the Protest was created_
_active is whether or not this Protest's time has been completed_

###Failure/Error:
```
json {
    "error": [error message]
}
```

##Errors
Possible errors include,
```
Invalid request
```
_Not enough data was provided or was named incorrectly_
```
Protest does not exist
```
```
Index could not be parsed
```

##Notes
12/29/16: No notes.