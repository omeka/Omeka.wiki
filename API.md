This documentation is a work in progress and subject to change. Assume that resources (records) must be accessible to the consumer, public or via authentication.

# API URL
`//example.com/api[/:version]`

# Requests

## Generic Requests
`GET /:record-types`

> Return data about records

### Params
* page: int
* per_page: int

`GET /:record-types/:id`

> Return data about the specified record.

## Record Types
`GET /record-types`

> Return available records (must be registered) and HTTP methods for each record (`GET`, `POST`, `PUT`, `DELETE`).

## Collections
`GET /collections`

> Return data about collections.

### Params
* public: bool
* featured: bool
* added_since: timestamp
* modified_since: timestamp
* owner (user): int

`GET /collections/:id`

> Return data about the **specified** collection.

## Items
`GET /items`

> Return data about items.

### Params
* collection: int
* item_type: int
* featured: bool
* public: bool
* added_since: timestamp
* modified_since: timestamp
* owner (user): int

`GET /items/:id`

> Return data about the specified collection.

## Files
`GET /files`

### Params
* item: int
* order: int
* size_greater_than: int
* has_derivative_image: bool
* mime_type: str
* added_since: timestamp
* modified_since: timestamp

`GET /files/:id`

## Item Types
`GET /item-types`
`GET /item-types/:id`

## Element Sets
`GET /element-sets`
`GET /element-sets/:id`

## Elements
`GET /elements`
`GET /elements/:id`

## Users
`GET /users`
`GET /users/:id`

## Tags
`GET /tags`

## Plugins
`GET /plugins`
`GET /plugins/:name`