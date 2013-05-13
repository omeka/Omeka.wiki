Return data about plugins:

```
GET /plugins
```

### Parameters
* **active**: boolean

Return data about the specified item:

```
GET /plugins/:name
```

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