# Requests

## Create Restaurant
Adds a new restaurant and its address to the database.

### Endpoint
`/api/restaurant/create`

### Method Header
`POST`

### JSON Format

``` JSON
{
    "restaurant_name":"Tesla",
    "category":"American",
    "address":"3500 Deer Creek Rd, Palo Alto, CA 94304, USA",
    "state": "California",
    "city": "Palo Alto",
    "zip_code": "94304"
}
```

# Update Restaurant
Updates a restaurant's name or category using a `"restaurant_id"`.

## Endpoint
`/api/restaurant/update`

## Method Header
`POST`

## JSON Format
``` JSON
{
    "restaurant_id":"1",
    "restaurant_name":"SpaceX",
    "category":"American"
}
```


# Add Address to Restaurant
Adds a new address to a restaurant by its `"restaurant_id"`.

## Endpoint
`/api/restaurant/add/address`

## Method Header
`POST`

## JSON Format
``` JSON
{
    "restaurant_id":"1",
    "address":"18390 NE 68th St, Redmond, WA 98052, USA",
    "state": "Washington",
    "city": "Redmond",
    "zip_code": "98052"
}
```

# Query Restaurants
Queries a list of restaurants constrained using the URL query string. Queries are in the form of, "find all restaurants called `"restaurant_name"` in `"city"` of the category `"category"` with an average total rating (custom comparator `"gle"=` `"gt" (greater than)` `"lt" (less than)`  `"gte" (greater than or equal to)` `"lte" = (less than or equal to)` `"e" = (equal to)`) `"total-score"`". Omitting a field in the JSON request omits the constraint in the query. If no constraints are listed, then a list of all restaurants will be returned.

## Endpoint
`/api/restaurant/query/?name={restaurant_name}&category={category}&total-score={[1-5]}&gle={["gt"|"lt"|"gte"|"lte"|"e"]}`

## Method Header
`GET`

## Example
`/api/restaurant/query/?name=SpaceX&category=American&total-score=5&gle=gte`