* [GET user](https://github.com/omeka/Omeka/wiki/API-:-Users#get-user)
* [GET users](https://github.com/omeka/Omeka/wiki/API-:-Users#get-users)
* [POST user](https://github.com/omeka/Omeka/wiki/API-:-Users#post-user)

## GET user
Return data about the specified user.

### Request
```
GET /users/:id
```

### Response
```json
{
  "id": 1,
  "url": "/users/1",
  "username": "janedoe",
  "name": "Jane Doe",
  "email": "janedoe@example.com",
  "active": true,
  "role": "super"
}
```

## GET users
Users cannot be browsed.

## POST user
Users cannot be created.