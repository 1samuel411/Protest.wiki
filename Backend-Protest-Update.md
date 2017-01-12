# Update a Protest
```
/Protest/Update
```

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
sessionToken = [string]
index = [int]
protestPicture = [string]
name = [string]
description = [string]
location = [string]
latitute = [float]
longitude = [float]
date = [string]
donationsEmail = [string]
donationTarget = [string]
```
* _sessionToken is used to authenticate the update_
* _index is the index of the Protest we are going to update_
* _pictures are used as 128x128_

##Response
###Example
```
/Protest/Update?protestPicture=pictures.com/icon&name=MyProtest&description=Mydesc...
```
###Success:
```
json {
    "success": "Successfully updated protest",
    "index": 1
}
```
_index contains the index of the protest_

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
Index does not exist
```
```
Donations target could not be parsed
```
```
Coordinates could not be parsed
```
```
Index could not be parsed
```
```
Session Token does not exist
```

##Notes
12/29/16: No notes.