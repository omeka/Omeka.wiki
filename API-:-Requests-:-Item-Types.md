Return data about item types:

```
GET /item_types
```

### Parameters
* **name**: string

Return data about the specified item type:

```
GET /item_types/:id
```

### Response

```json
[
  {
    "id": 1,
    "url": "/item_types/1",
    "name": "Text",
    "description": "A resource consisting primarily of words for reading.",
    "elements": {"count": 10, "url": "/elements?item_type=1"},
    "items": {"count": 100, "url": "/items?item_type=1"}
  }
]
```