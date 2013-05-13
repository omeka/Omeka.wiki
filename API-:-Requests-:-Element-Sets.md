Return data about element sets:

```
GET /element_sets
```

### Parameters
* **name**: string
* **record_type**: string

Return data about the specified element set:

```
GET /element_sets/:id
```

### Response

```json
[
  {
    "id": 1,
    "url": "/element_sets/1",
    "record_type": null,
    "name": "Dublin Core",
    "description": "The Dublin Core metadata element set is common to all Omeka records.",
    "elements": {"count": 100, "url": "/elements?element_set=1"}
  }
]
```
