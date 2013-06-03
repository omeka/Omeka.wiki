## GET item type
Return data about the specified item type.

### Request
```
GET /item_types/:id
```

### Response
```json
{
  "id": 1,
  "url": "/item_types/1",
  "name": "Text",
  "description": "A resource consisting primarily of words for reading.",
  "elements": [
    {"id": 1, "order": 3},
    {"id": 2, "order": 2},
    {"id": 3, "order": 1},
  ],
  "items": {"count": 100, "url": "/items?item_type=1"}
}
```

## GET item types
Return data about item types.

### Request
```
GET /item_types
```

#### Parameters
* **name**: string

### Response
An array of JSON item type representations (see above).

## POST item type
Create a new item type.

### Request
```
POST /item_types
```

```json
{
  "name": "Text",
  "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
  "elements": [
    {"id": 1, "order": 3},
    {"id": 2, "order": 2},
    {"id": 3, "order": 1},
  ]
}
```

### Response
```header
Location: http://yourdomain.com/api/item_types/:id
```

An JSON representation of the newly created item type (see above).