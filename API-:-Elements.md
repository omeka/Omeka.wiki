## GET element
Return data about the specified element:

### Request
```
GET /elements/:id
```

### Response
```json
{
  "id": 1,
  "url": "http://yourdomain.com/api/elements/1",
  "name": "Text",
  "order": 1,
  "description": "Any textual data included in the document",
  "comment": null,
  "element_set": {"id": 1, "url": "http://yourdomain.com/api/element_sets/1"},
  "element_texts": {"count": 100, "url": "http://yourdomain.com/api/element_texts?element=1"}
}
```

## GET elements
Return data about elements:

### Request
```
GET /elements
```

#### Parameters
* **element_set**: integer
* **order**: integer
* **name**: string

### Response
An array of JSON element representations (see above).