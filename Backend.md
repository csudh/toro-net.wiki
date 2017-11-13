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

## List partial users based on degree of friendship

This method provides a listing of users in the database based on the degree of friendship for a given user.  If none exist, an empty array is returned, otherwise a `200` (OK) is returned.

**Expects**
- Authenticated request
- Method: `GET`
- Endpoint: `/api/users/list/<uuid>/<degree>/[<cut_off>]`

**Provides**
- List of all users in the system who are within the mentioned degree for a given user.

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

## List partial users based on keyword search

This method provides a listing of users in the database based on a keyword that is searched on the first name and the last name of the users in the system.  If none exist, an empty array is returned, otherwise a `200` (OK) is returned.

**Expects**
- Authenticated request
- Method: `GET`
- Endpoint: `/api/users/list/<keyword>`

**Provides**
- List of all users in the system whose first name/last name contains the keyword text.

Example: 

/api/users/list/<keyword>
```json
[ { "id" : "123",
    "username" : "joe",
    "email" : "joe@mail.com",
    "fullname" : "Joseph Jones"},
{ "id" : "234",
    "username" : "jjoseph",
    "email" : "jose@mail.com",
    "fullname" : "Jeni Joseph"}
]
```

## Create Single
This method generates a record for the user in the database. Returns `201`(Created) if successful, `406` (Not acceptable) or `500` (Internal Server Error), `507` (Insufficient Storage Error) otherwise.

**Expects**
- Authenticated request
- Method: `POST`
- Endpoint: `/api/admin/users/privilege`

**Provides**
- Success or error code

Example: 

REQUEST OBJECT:

```json
{
 "displayName" : "joe",
 "username" : "joe1",
 "email" : "joe1@gmail.com",
 "uuid" : "idone",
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
- Endpoint: `/api/users/uuid`

**Provides**
- The json object containing the user record.

Example:

`302` Found
```json
{
 "displayName": "john",
 "username": "JohnT",
 "email": "jtran@csudh.edu",
 "avatar": "image.png"
}
```

## Update Single

This method updates an existing record of a user. If none exists returns `204` or on success, returns `200`.

**Expects**
- Authenticated request
- Method : `POST`
- Endpoint: `/api/users/update/<uuid>`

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
 "message": "User record doesn't exist!"
}
```
## Delete Single

This method deletes an existing record of a user. If record does not exist then returns `204`(No Content) or returns `200`(OK) when successful.
   
**Expects**
- Authenticated Request
- Method: `DELETE`
- Endpoint: `/api/users/delete/<uuid>`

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
 "message": "User record doesn't exist!"
} 
```                                     
# `/posts/`

## Create Post
        
 This method generates a record for a post in the database. Returns `201`(Created) if successful, `406` (Not acceptable), `500` (Internal Server Error), `507` (Insufficient Storage Error), `413` (Payload Too Large) if content exceeds limits, `415` (Unsupported Media Type) if user inserts unknown characters.  
   
**Expects**
- Authenticated Request
- Method: `POST`
- Endpoint: `/api/posts/create`

**Provides**

- Success if post is created or error code if there is a problem.

Example:

REQUEST OBJECT:

```json
{
 "username" : "user1",
 "title" : "title1",
 "content" : "text/media",
 "timestamp": "DateTime"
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
        
     This method provides the record of a single post. If none exist, then return `204`(No Content) or return `302`(Found).
        
**Expects**
  
- Authenticated Request
- Method: `GET`
- Endpoint: `/api/posts/post=<posts_id>`

**Provides**
         
- The JSON object containing the post record.
            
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

    This method updates an existing record of a post. If none exists returns `204`(No Content) if success, returns `200`(OK), or if not authorized `401`(Unauthorized).
    
**Expects**
- Authenticated Request
- Method: `POST`
- Endpoint: `/api/posts/update/post=<post_id>`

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
 "message": "Post record doesn't exist!"
}
```         
   
## Delete Post
    This method deletes an existing record of a post. If record does not exist then returns `204`(No Content), returns `200`(OK) when successful, or if not authorized `401`(Unauthorized).

**Expects**
- Authenticated Request
- Method: DELETE
- Endpoint: /api/posts/delete/post=<post_id>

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
 "message": "Post record doesn't exist!"
}
```
## Deleting Multiple Posts

This method deletes an existing record of multiple posts. If records does not exist then returns `204`(No Content), returns `200`(OK) when successful, or if not authorized `401`(Unauthorized).

**Expects**
- Authenticated Request
- Method: `DELETE`
- Endpoint: `/api/posts/delete/id=1&id=2&id=3`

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
 "message": "Posts record doesn't exist!"
}
```

## List all Posts based on keyword search
        
     This method provides a list of all posts that contain the keyword used for searching. If none exist, then return `204`(No Content) or return `302`(Found).
        
**Expects**
 - Authenticated Request
 - Method: DELETE
 - Endpoint: /api/posts/delete/post=<post_id>

**Provides**
 - The JSON object for success or error message.
            
            
Example:

`302` Found
```json
[{
  "title"  : "title-of-post",
  "content": "text",
  "username": "JohnT",
  "timestamp": "10-27-2017 11:30:00AM"
},
 {
  "title"  : "title-of-post",
  "content": "text/media",
  "username": "Joe",
  "timestamp": "10-29-2017 11:30:00PM"
 }
]
```

`204` No content
```json
{
 "code": 204,
 "message": "Post record doesn't exist!"
}
```
## List partial posts based on specified range of dates.

This method provides a listing of posts from the database based on the range of dates provide in the fields FROM and TO. If none exist, an empty array is returned, otherwise a `200` (OK) is returned.

**Expects**
- Authenticated request
- Method: `GET`
- Endpoint: `/api/posts/list/userid=<uuid>&from=201710301200&to=201710301400`

**Provides**
- List of all posts in the system for a given user which are within the range of dates specified in FROM and TO.

Example: 

```json
[ { "title" : "Hello World!",
    "content" : "ground is shaking",
    "username" : "joe@shmoe.com"},
{  "title" : "Did you feel it?",
    "content" : "earthquake 7.1!",
    "username" : "alfred@csudh.com"}
]
```

# `/sessions/`

## Create Session

This method creates a session for a given user when the user logs in. A `200` (OK) is returned on success.

**Expects**
- Authenticated request
- Method: `POST`
- Endpoint: `/api/sessions/create`

**Provides**
- A session id for the user which is to be added to the user's browser's cookie for later request-response exchanges.

Example:

REQUEST OBJECT:

```json
{
"session": {
 "username" : "Julia",
 "password" : "qhegfr787hasdbj",
}
}
```
RESPONSE OBJECT:

```json
{
  "ID": "adf4238a-882b-9ddc-4a9d-5b6758e4159e"
}
```

## Delete Session
 
This method deletes an existing session when the user logs out or upon expiry of session time. If the session Id is malformed `400` ( Bad Request) is returned, If the session Id does not exist or already expired, a `200` is still returned but no action is taken.

**Expects**
- Authenticated request
- Method: `DELETE`
- Endpoint: `/api/sessions/delete/id=<session_id>`

**Provides**
- A success message if session is successfully deleted or returns an error message.

Example:

`200` OK
```json
{
 "code" : 200,
 "message" : "Successfully deleted the session!"
}
```