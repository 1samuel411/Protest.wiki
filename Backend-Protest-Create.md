# Create a Protest
```
/Protest/Create
```

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
protestPicture [string]
name [string]
description [string]
location [string]
latitute [float]
longitude [float]
date [string]
sessionToken = [string]
```
* _sessionToken is used to authenticate the creation_
* _pictures are used as 128x128_

### Optional:
```
donationsEmail [string]
donationTarget [float]
```

##Response
###Example
```
/Protest/Create?protestPicture=pictures.com/icon&name=MyProtest&description=Mydesc...
```
###Success:
```
json {
    "success": "Successfully created protest",
    "index": 1
}
```
_index contains the new index of the protest_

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
Donations target could not be parsed
```
```
Coordinates could not be parsed
```
```
Session Token does not exist
```

##Notes
12/29/16: No notes.