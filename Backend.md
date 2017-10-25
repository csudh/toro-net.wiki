Tables and Connections

# `/users/`

## List All

This method provides a listing of all users in the database.  If none exist, an empty array is returned, otherwise a `200` (OK) is returned.

**Expects**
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

This method provides the record of a single user. If none exists returns `204` or return `200`.

**Expects**
- method : GET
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