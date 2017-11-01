Tables and Connections

# `/users/`

## List All

This method provides a listing of all users in the database.  If none exist, an empty array is returned, otherwise a `200` (OK) is returned.

**Expects**
- Authenticated request
- Method: `GET`
- Endpoint: `/api/users/all`

**Provides**
- List of all users in the system

Example: 

```json
[ { "id" : "123",
    "username" : "joe",
    "email" : "joe@mail.com",
    "fullname" : "Joseph Jones"},
{ "id" : "234",
    "username" : "mike",
    "email" : "mike@mail.com",
    "fullname" : "Michaels Jones"}
]
```
## Create Single
This method generates a record for the user in the database. Returns 201(Created) if successful, `406` (Not acceptable) or `500` (Internal Server Error), `507` (Insufficient Storage Error) otherwise.

**Expects**
- Authenticated request
- Method: `POST`
- Endpoint: `/api/users/register`

**Provides**
- Success or error code

Example: 

REQUEST OBJECT:

```json
{
 "displayName" : "joe",
 "username" : "joe1",
 "email" : "joe1@gmail.com",
 "password" : "qiyh4XPJGsOZ2MEAyLkfWqeQ",
 "question1" : "answer1",
 "question2" : "answer2",
 "createdAt" : "10-10-2017 03:45:76PM"

}
```
RESPONSE OBJECT:

`201` Created
```json
{
"code": 201,
"message": "success"
}
```

`406` Unacceptable
```json
{
"code": 406,
 "message": "User Already Exists!"
}
```

## Read Single

This method provides the record of a single user. If none exists returns `204`(No Content) or return `302`(Found).

**Expects**
- Authenticated request
- Method : `GET`
- Endpoint: `/users/?email=<user_email>`

**Provides**
- The json object containing the user record.

Example:

`302` Found
```json
{
"displayName": "john",
"username": "JohnT",
"email": "jtran@csudh.edu"
"avatar" : <image>
}
```
## Update Single

This method updates an existing record of a user. If none exists returns `204` or on success, returns `200`.

**Expects**
- Authenticated request
- Method : `POST`
- Endpoint: `/api/users/update?id=<user_id>`

**Provides**
- The json object for action successful or error message if update couldn't be performed.

Example:

`200` OK
```json
{
"code": 200,
"message": "success"
}
```

`204` No content
```json
{
 "code": 204,
 "message": "User  record doesn't exist!"
}
```
## Delete Single

This method deletes an existing record of a user. If record does not exist then returns 204(No Content) or returns 200(OK) when successful.
   
**Expects**
            - Authenticated Request
            - Method: `DELETE`
            - Endpoint: `/api/user/delete?id=<user_id>`

**Provides**
            - The JSON object for success or error message.

Example:

`200` OK
```json
{
 "code": 200,
 "message": "success"
}
```

`204` No content
```json
{
     "code": 204,
     "message": "User  record doesn't exist!"
} 
```                                     
# `/posts/`

## Create Post
        
 This method generates a record for a post in the database. Returns 201(Created) if successful, 406 (Not acceptable), 500 (Internal Server Error), 507 (Insufficient Storage Error), 413 (Payload Too Large) if content exceeds limits, 415 (Unsupported Media Type) if user inserts unknown characters.  
   
** Expects **
            Authenticated Request
            Method: POST
            Endpoint: /api/posts/create

** Provides **

            Success or error code.
Example:

REQUEST OBJECT:
```json
{
username : "user1",
title : "title1",
content : text/media,
timestamp: DateTime
}
```

RESPONSE OBJECT:
`201` Created
```json
{
   "code": 201,
   "message": "success"
}
```
`413` Payload too large
```json
{
  "code": 413,
  "message": "Maximum size exceeded!"
}
```    
## Read Post   
        
     This method provides the record of a single post. If none exist, then return 204(No Content) or return 302(Found).
        
**Expects**
  
Authenticated Request
Method: GET
Endpoint: /posts/?postid=<posts_id>

**Provides**
         
The JSON object containing the post record.
            
Example:
`302` Found
```json
{
    "title"  : "title-of-post",
    "content": "text",
    "username": "JohnT"
}
```
`204` No content
```json
{
                 "code": 204,
                 "message": "Post record doesn't exist!"
}
```

## Update Post

    This method updates an existing record of a post. If none exists returns 204(No Content) if success, returns 200(OK), or if not authorized 401(Unauthorized).
    
**Expects**
            Authenticated Request
            Method: POST
            Endpoint: /api/posts/update/?post=<post_id>

**Provides**
            The JSON object for success or error message.
            
Example:
                
`200` OK
```json
                {
                    "code": 200,
                    "message": "success"
                }
```

`204` No content
```json
                {
                 "code": 204,
                 "message": "Post record doesn't exist!"
                }
```         
   
## Delete Post
    This method deletes an existing record of a post. If record does not exist then returns 204(No Content), returns 200(OK) when successful, or if not authorized 401(Unauthorized).

**Expects**
            Authenticated Request
            Method: DELETE
            Endpoint: /api/posts/delete?id=<post_id>

**Provides**
            The JSON object for success or error message.
            
Example:
`200` OK
```json
{
                    "code": 200,
                    "message": "success"
 }
```
`204` No content
```json
{
                 "code": 204,
                 "message": "Post record doesn't exist!"
}
```

## List all Posts based on keyword search
        
     This method provides a list of all posts that contain the keyword used for searching. If none exist, then return 204(No Content) or return 302(Found).
        
**Expects**
  
Authenticated Request
Method: GET
Endpoint: /api/posts?search=<search_text>

**Provides**
         
The JSON object containing an array of posts.
            
Example:
`302` Found
```json
[{
    "title"  : "title-of-post",
    "content": "text",
    "username": "JohnT"
    "timestamp": 10-27-2017 11:30:00AM
},
{
    "title"  : "title-of-post",
    "content": text/media,
    "username": "Joe"
    "timestamp": 10-29-2017 11:30:00PM
}
]
```

`204` No content
```json
{
                 "code": 204,
                 "message": "Post record doesn't exist!"
}       