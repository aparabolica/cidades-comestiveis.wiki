# API Reference

## Index of calls
* Users: [new](#new-user), [get](#retrieve-a-user), [list](#list-users), [update](#update-user), [delete](#delete-user)
* Resources: new, get, list, update, delete
* Resource categories: new, get, list, update, delete
* Land: new, get, list, update, delete
* Initiatives: new, get, list, update, delete


## Calls description

### Users API calls

---

#### New user

```
POST /api/v1/users
```

##### Input

 - `name`: *string* User name
 - `email`: *string* User e-mail
 - `password`: *string* Password
 - `longitude`: *number* User longitude *(optional)*
 - `latitute`: *number* User latitude *(optional)*


##### Response

Status codes:
 - `201` Created successfully
 - `400` Bad request

On success, returns the created user.

[back to index]

---

### Retrieve an user

```
GET /api/v1/users/:id
```

#### Response

Object containing user data

Response body:
  * `id` _int_
  * `name` _string_
  * `location` _[lon, lat]_ pair of location coordinates, if logged as the same user

Response body example:

```json
{
  "id": 1,
  "name": "João da Silva",
  "location": [-3.53198127, -10.3964720]
}
```

---

### List of users

```
GET /api/v1/users
```

#### Input filter parameters

  - `per_page`: _number_ default: 10. maximum: 20 (optional)
  - `page`: _number_ (optional)

#### Response

Object containing user data

Status codes:
 - `200` Ok
 - `400` Bad request

Response body:
 - `count` _int_
 - `per_page` _int_
 - `page` _int_
 - `data` _[[sensor](#response-4)]_

---


### Update an user

**Authentication needed**: logged with same user id.
```
PUT /api/v1/users/:id
```

#### Input

 - `name`: *string* User name *(optional)*
 - `old_password`: *string* Old password *(needed if new password is present)*
 - `new_password`: *string* New password *(optional)*
 - `longitude`: *number* User longitude *(optional)*
 - `latitute`: *number* User latitude *(optional)*

#### Response

Status codes:
 - `200` Ok
 - `400` Bad request
 - `401` Unauthorized
 - `404` Not found

On success, returns the updated user.

[back to index]

### Delete an user

Authentication needed: must be admin with different user id.
```
DELETE /api/v1/user/:id
```

#### Response

Status codes:
 - `204` Reading deleted successfully
 - `401` Unauthorized
 - `404` Not found

 [back to index]

[back to index]: #api-calls
