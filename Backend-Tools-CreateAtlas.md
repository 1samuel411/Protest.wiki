# Set Icon
```
/Tools/CreatAtlas
```

A maximum of 32 pictures can be inputted. An atlas of the size of 1024x512 is outputted and black space in any empty spots.

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
pictures = [string[]]
```
_pictures contains an array of all the pictures to load_
##Response
###Example
```
/User/SetIcon?sessionToken=0&profileIcon=[img]
```

###Success:
```
[IMAGE]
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
Maximum amount entered
```
_More than 32 pictures entered_

##Notes
1/1/17: No notes.