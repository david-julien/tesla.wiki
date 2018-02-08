# Requests

## Create User
Adds a user to the database.

### Endpoint
`/api/user/create`

### Header
`POST`

### JSON Format
``` JSON
{
    "first_name":"Elon",
    "last_name":"Musk",
    "phone":"1234567891"
}
```


## Update User
Updates a user in the database with the corresponding fields in the JSON request. The `"user_id"` field in the JSON request is used as the primary key and is therefore required, all subsequent fields are optional.

### Endpoint
`/api/user/update`

### Header
`POST`

### JSON Format
``` JSON
{
    "user_id":"1",
    "first_name":"Elon",
    "last_name":"Musk",
    "phone":"1234567891"
}
```


## Get User Info
Gets the user information for a `"user_id"`.

### Endpoint
`/api/user/get`

### Header
`GET`

### JSON Format
``` JSON
{"user_id":"1"}
```


## Get All Users' Info
Gets a list of all the users in the database.

### Endpoint
`/api/user/getall`

### Header
`GET`