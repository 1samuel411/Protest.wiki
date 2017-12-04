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

## Response
### Example
```
/Location/GetCoords?location=WhiteHouse
```
### Success:
```
json {
    "success": "Successfully got the coordinates",
    "address": "1600 Pennsylvania Ave NW, Washington, DC 20500, USA"
    "x": 38.898,
    "y": 77.036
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
* _Invalid request will be returned if no location is inputted or no location could be found_

## Notes
12/29/16: No notes.