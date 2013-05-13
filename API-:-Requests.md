* [API Index](https://github.com/omeka/Omeka/wiki/API)

## URL

```
yourdomain.com/api/
```

## Global Parameters

### Parameters
* **key**: string, API key authentication
* **callback**: string, JSONP function name
* **pretty_print**: on/off, Pretty print the JSON output

## Generic Requests

Return data about resources (most often records):

```
GET /:resources
```

### Parameters
* **page**: integer

Return data about the specified resource (most often a specific record):

```
GET /:resources/:id
```