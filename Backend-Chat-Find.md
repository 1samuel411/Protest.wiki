# Finds Chats
```
/Chat/Find
```

* Returns only the top 100 most recent chats.

## Request Types
**POST** | **GET**

## Parameters
### Required: 
```
protest = int
```

## Response
### Example
```
/Chat/Find?protest=17
```

### Success:
```
json {
    "chats" [
    {
        "id":1,
        "user":2,
        "picture":"http://website.com/128x128.png",
        "body":"hello!",
        "time":2.4.6.8.10.12
    },
    {...
    },
    {...
    } ]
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
Invalid request
```
_Data is missing from the request or is not formatted correctly_

## Notes
1/14/17: No notes.