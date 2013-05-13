Return data about elements:

```
GET /elements
```

### Parameters
* **element_set**: integer
* **order**: integer
* **name**: string

Return data about the specified element:

```
GET /elements/:id
```

### Response

```json
[
  {
    "id": 1,
    "url": "/elements/1",
    "element_set": {"id": 1, "url": "/element_sets/1"},
    "order": 1,
    "name": "Text",
    "description": "Any textual data included in the document",
    "comment": null,
    "element_texts": {"count": 100, "url": "/element_texts?element=1"}
  }
]
```
