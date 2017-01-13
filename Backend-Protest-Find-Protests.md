# Find Protests
```
/Protest/FindProtests
```

* Max of 500 are retrieved

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
index = [integer[]]
OR
name = [string]
OR
latitude = [int]
AND
longitude = [int]
```
* Name is used to search through Protests. It will also check against locations when retrieving data.

##Response
###Example
```
/Protest/FindProtests?index=1,2
```
```
/Protest/FindProtests?name=protestName
```
###Success:
```
json {
  "protests:" [
  {
    "id":1,
    "protestPicture":"http://picture.com/128x128.png/",
    "name":"our name",
    "location":"a location in the world",
    "date":"17.1.12.22.30.33",
    "going":20,
    "likes":44
  },
  {...
  },
  {...
  },
  ]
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
_No protests with the provided *index* could be found_
```
Index could not be parsed into a string
```
_*index* is not provided as an integer_
```
Latitude or longitude could not be parsed
```
```
Invalid request
```
_No input could be found_

##Notes
12/29/16: No notes.