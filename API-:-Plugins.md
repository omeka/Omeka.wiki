## GET plugin
Return data about the specified item.

### Request
```
GET /plugins/:id
```

### Response
```json
{
  "id": 1,
  "url": "http://yourdomain/api/plugins/1",
  "name": "ExhibitBuilder",
  "active": true,
  "version": "2.0"
}
```

## GET plugins
Return data about plugins.

### Request
```
GET /plugins
```

#### Parameters
* **active**: boolean

### Response
An array of JSON plugin representations (see above).

## POST plugin
Plugins cannot be created.