Return data about users:

```
GET /users
```

### Parameters
* **active**: boolean
* **role**: string

Return data about the specified item:

```
GET /users/:id
```

### Response

```json
[
  {
    "id": 1,
    "url": "/users/1",
    "username": "janedoe",
    "name": "Jane Doe",
    "email": "janedoe@example.com",
    "active": true,
    "role": "super"
  }
]
```