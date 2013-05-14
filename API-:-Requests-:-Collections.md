Return data about collections:

```
GET /collections
```

### Parameters
* **public**: boolean
* **featured**: boolean
* **added_since**: string (ISO 8601)
* **modified_since**: string (ISO 8601)
* **owner** (user): integer

Return data about the specified collection:

```
GET /collections/:id
```

### Response

```json
{
  "id": 1,
  "url": "/collections/1",
  "owner": {"id": 1, "url": "/users/1"},
  "public": true,
  "featured": false,
  "added": "2013-03-27T08:17:37+00:00",
  "modified": "2013-04-21T15:05:07+00:00", 
  "items": {"count": 100, "url": "/items?collection=1"},
  "element_texts": [
    {
      "html": false,
      "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "element_set": {"id": 1, "url": "/element_sets/1", "name": "Dublin Core"},
      "element": {"id": 1, "url": "/elements/1", "name": "Title"}
    }
  ]
}
```