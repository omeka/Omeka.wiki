## URL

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

## Global Parameters

### Parameters
* **key**: string, API key authentication
* **callback**: string, JSONP function name
* **pretty_print**: on/off, Pretty print the JSON output

## Generic Requests

Return data about the specified resource (most often a specific record):

```
GET /:resources/:id
```

Return data about resources (most often records):

```
GET /:resources
```

### Parameters
* **page**: integer

Create a new resource:

```
POST /:resources
```