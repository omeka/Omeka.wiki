This documentation is a work in progress and subject to change. Assume that resources (records) must be accessible to the consumer, public or via authentication.

# URL
```
yourdomain.com/api[/:version]
```

# GET Requests

## Generic Requests

Return data about records:

```
GET /:record-types
```

### Parameters
* page: int
* per_page: int

Return data about the specified record:

```
GET /:record-types/:id
```

## Record Types

Return available records (must be registered) and HTTP methods for each record (`GET`, `POST`, `PUT`, `DELETE`):

```
GET /record-types
```

## Collections

Return data about collections:

```
GET /collections
```

### Params
* public: bool
* featured: bool
* added_since: timestamp
* modified_since: timestamp
* owner (user): int

Return data about the specified collection:

```
GET /collections/:id
```

## Items

Return data about items:

```
GET /items
```

### Params
* collection: int
* item_type: int
* featured: bool
* public: bool
* added_since: timestamp
* modified_since: timestamp
* owner (user): int

Return data about the specified item:

```
GET /items/:id
```

## Files

Return data about files:

```
GET /files
```

### Params
* item: int
* order: int
* size_greater_than: int
* has_derivative_image: bool
* mime_type: str
* added_since: timestamp
* modified_since: timestamp

Return data about the specified item:

```
GET /files/:id
```

## Item Types

```
GET /item-types
```

```
GET /item-types/:id
```

## Element Sets

```
GET /element-sets
```

```
GET /element-sets/:id
```

## Elements

```
GET /elements
```

```
GET /elements/:id
```

## Users

```
GET /users
```

```
GET /users/:id
```

## Tags

```
GET /tags
```

## Plugins

```
GET /plugins
```

```
GET /plugins/:name
```