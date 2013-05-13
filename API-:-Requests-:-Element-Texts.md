Return data about element texts:

```
GET /element_texts
```

### Parameters

* **record_type**: string
* **record_id**: integer
* **element**: integer

### Response

```json
[
  {
    "record": {
        "id": 1, 
        "url": "/items/1", 
        "type": "Item"
    },
    "element_set": {
        "id": 1, 
        "url": "/element_sets/1", 
        "name": "Dublin Core"
    },
    "element": {
        "id": 1, 
        "url": "/elements/1", 
        "name": "Title"
    },
    "html": false,
    "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
  },
  {
    "record": {
        "id": 2, 
        "url": "/items/2", 
        "type": "Item"
    },
    "element_set": {
        "id": 1, 
        "url": "/element_sets/1", 
        "name": "Dublin Core"
    },
    "element": {
        "id": 2, 
        "url": "/elements/2", 
        "name": "Description"
    },
    "html": false,
    "text": "Nunc ante ante, mollis at euismod nec, hendrerit vitae turpis."
  }
]
```