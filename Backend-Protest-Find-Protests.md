# Find Protests
```
/Protest/FindProtests
```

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
_No users with the provided *index* could be found_
```
Index could not be parsed into a string
```
_*index* is not provided as an integer_
```
Invalid request
```
_No *index* or *sessionToken* input could be found_

##Notes
12/29/16: No notes.