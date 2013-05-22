## GET plugin
Individual plugins cannot be shown.

## GET plugins
Return data about plugins.

### Request
```
GET /plugins
```

#### Parameters
* **active**: boolean

### Response
```json
{
  "id": 1,
  "url": "/plugins/1",
  "name": "ExhibitBuilder",
  "active": true,
  "version": "2.0"
}
```

## POST plugin
Plugins cannot be created.