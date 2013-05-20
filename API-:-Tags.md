* [GET tag](https://github.com/omeka/Omeka/wiki/API-:-Tags#get-tag)
* [GET tags](https://github.com/omeka/Omeka/wiki/API-:-Tags#get-tags)
* [POST tag](https://github.com/omeka/Omeka/wiki/API-:-Tags#post-tag)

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
},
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
