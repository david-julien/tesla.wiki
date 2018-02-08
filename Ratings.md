# Requests

## Create Rating
Creates a rating by a `"user_id"` for an `"address_id"`. Ratings are written by a user for a location a user can only give a rating to a restaurant per location.

### Endpoint
`/api/rating/create`

### Method Header
`POST`

### JSON Format
```JSON
{
    "cost":5,
    "food":4,
    "cleanliness":3,
    "service":2,
    "address_id":"1",
    "user_id":"1"
}
```

## Update Rating
Update rating is used to update a rating's score values based on its `"rating_id"`.

### Endpoint
`/api/rating/update`

### Method Header
`POST`

### JSON Format
``` JSON
{
    "rating_id":"1",
    "cost":5,
    "food":4,
    "cleanliness":3,
    "service":2
}
```

## Get All Ratings by User
Gets all the ratings written by a specific user (`"user_id"`).

### Endpoint
`/api/rating/getall/by/user`

### Method Header
`GET`

### JSON Format
``` JSON
{"user_id":"1"}
```


## Get All Ratings by Location
Gets all the ratings written by a specific location (`"address_id"`).

### Endpoint
`/api/rating/getall/by/location`

### Method Header
`GET`

### JSON Format
``` JSON
{"address_id":"1"}
```