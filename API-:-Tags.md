## GET item
Return data about the specified tag.

### Request
```
GET /tag
```

### Response
```json
{
  "id": 1,
  "url": "http://yourdomain.com/api/tags/1",
  "name": "foo"
}
```

## GET items
Return data about tags.

### Request
```
GET /tags
```

### Response
An array of JSON tag representations (see above).

## POST tag
New tags must me created via the owner record.

## DELETE tag
Delete a tag.

### Request
```
DELETE /tags/:id
```

### Response
An `204 No Content` response.