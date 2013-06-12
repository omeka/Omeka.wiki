## Endpoint URL
```
yourdomain.com/api/
```

## Pagination
For index requests using the defualt controller, pagination is set in the response's `Link` header:
```header
Link: <http://yourdomain.com/api/items?page=1&per_page=50>; rel="first", 
      <http://localhost/omeka/api/items?page=10&per_page=50>; rel="last", 
      <http://localhost/omeka/api/items?page=1&per_page=50>; rel="previous", 
      <http://localhost/omeka/api/items?page=3&per_page=50>; rel="next"
```

## Global GET Parameters
* **key**: string, API key authentication
* **callback**: string, JSONP function name
* **pretty_print**: on/off, Pretty print the JSON output

## Generic Requests

`POST` and `PUT` requests are designed to take a JSON payload that is essentially identical to a `GET` response to the same resource. This makes it possible to, for example, `GET` an item, then modify the representation directly and `POST` or `PUT` it back to Omeka.

### GET a resource
Return data about the specified resource (most often a specific record):
```
GET /:resources/:id
```

### GET one or more resources
Return data about resources (most often records):
```
GET /:resources
```
* **page**: integer

A response of a resource using the default controller will include a non-standard `Omeka-Total-Results` header set to the total count of request results.

### POST a resource
Create a new resource:
```
POST /:resources
```

### PUT a resource
Update an existing resource:
```
PUT /:resource/:id
```

### DELETE a resource
Delete a resource
```
DELETE /:resource/:id
```