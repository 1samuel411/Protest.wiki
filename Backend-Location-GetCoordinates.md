# Get Coordinates
```
/Location/GetCoords
```

* Google is used to search a location.
* Coordinates are returned with precision of 4 decimals.

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
location = [string]
```
* _location is the location of the location to get_

##Response
###Example
```
/Location/GetCoords?location=UnitedStates
```
###Success:
```
json {
    "success": "Successfully got the coordinates",
    "x": 13.2938,
    "y": 3.2003
}
```
* _index contains the count_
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
```
Invalid request
```
* _Invalid request will be returned if no location is inputted_

##Notes
12/29/16: No notes.