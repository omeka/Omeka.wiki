## GET resource
Individual resources cannot be requested.

## GET resources
Return available API resources and information about them.

### Request
```
GET /resources
```

### Response
```json
{
  "resources": {
    "controller": "resources",
    "actions": ["index", "get"]
  },
  "items": {
    "record_type": "Item",
    "actions": ["index", "get", "post", "put", "delete"],
    "index_params": ["collection", "item_type", "featured", 
      "public", "added_since", "modified_since", "owner"]
  }
}
```

## POST resource
Resources cannot be created. They must be registered via the api_resources filter.