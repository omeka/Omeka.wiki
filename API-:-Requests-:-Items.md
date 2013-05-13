Return data about items:

```
GET /items
```

### Parameters
* **collection**: integer
* **item_type**: integer
* **featured**: boolean
* **public**: boolean
* **added_since**: string (ISO 8601)
* **modified_since**: string (ISO 8601)
* **owner** (user): integer

Return data about the specified item:

```
GET /items/:id
```

### Response

```json
[
  {
    "id": 1,
    "url": "/items/1",
    "item_type": {"id": 1, "url": "/item_types/1", "name": "Text"},
    "collection": {"id": 1, "url": "/collections/1"},
    "owner": {"id": 1, "url": "/users/1"},
    "public": true,
    "featured": false,
    "added": "2013-03-27T08:17:37+00:00",
    "modified": "2013-04-21T15:05:07+00:00", 
    "files": {"count": 100, "url": "/files?item=1"},
    "element_texts": {"count": 100, "url": "/element_texts?record_type=item&record_id=1"}
  }
]
```