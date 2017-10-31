Tables and Connections

# `/users/`

## List All

This method provides a listing of all users in the database.  If none exist, an empty array is returned, otherwise a `200` (OK) is returned.

**Expects**
- Authenticated request
- Method: `GET`
- Endpoint: `/users/all`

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
- Endpoint: `/register`

**Provides**
- Success or error code
Example: 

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

This method provides the record of a single user. If none exists returns `204` or return `302`.

**Expects**
- Authenticated request
- Method : GET
- Endpoint: /users/?email=<user_email>

**Provides**
- The json object containing the user record.

Example:

`302` Found
```json
{
"displayName": "john",
"username": "JohnT",
"email": "jtran@csudh.edu"
}
```
## Update Single

This method updates an existing record of a user. If none exists returns `204` or on success, returns `200`.

**Expects**
- Authenticated request
- Method : POST
- Endpoint: /api/users/update/?id=<user_id>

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
            Authenticated Request
            Method: POST
            Endpoint: /api/user/delete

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
     "message": "User  record doesn't exist!"
} 
```                                     


                