Tables and Connections

# `Users`

## List All

This method provides a listing of all users in the database.  If none exist, an empty array is returned, otherwise a `200` is returned.

**Expects**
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

