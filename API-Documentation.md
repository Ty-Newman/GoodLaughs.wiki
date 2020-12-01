The Goodlaughs API is organized around REST. Our API has predictable
resource-oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded
responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:

- [Users](#users)
- [Laughs](#laughs)
- [Ratings](#ratings)
- [Reviews](#reviews)

---

## Users

Endpoints for the `Users` resource:

- [Log In](#log-in) - `POST /api/session`
- [Sign Up](#sign-up) - `POST /api/users`
- [Log Out](#log-out) - `DELETE /api/session`
- [Retrieve Single User](#retrieve-single-user) - `GET /api/users/:id`

---

### Log In

Logs in an existing user

#### `POST /api/session`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `credential` | `string` | `username` or `email` of the user logging in | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.

---

### Sign Up

Creates a new user

#### `POST /api/users`

#### Body Parameters

| Parameter         | Type     | Description                         | Notes                        |
| :---------------- | :------- | :---------------------------------- | :--------------------------- |
| `username`        | `string` | Desired `username` of the new user  | required                     |
| `email`           | `string` | Desired `email` of the new user     | required                     |
| `password`        | `string` | Desired `password` of the new user  | required                     |
| `confirmPassword` | `string` | Repeated `password` of the new user | required, same as `password` |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.

---

### Log Out

Logs out the current user, **requires authentication with a cookie**

#### `DELETE /api/session`

#### Returns

Returns a [success message](#success-message) and remove the HTTP-only auth
cookie if successful, and returns an error otherwise.

---

### Retrieve Single User

#### `GET /api/users/:id`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |

#### Returns

Returns a [user object](#user-object) if successful, and returns an error
otherwise.

---

## Laughs

Endpoints for the `Laughs` resource:

- [Retrieve All Laughs](#retrieve-all-laughs) - `GET /api/laughs`
- [Retrieve a Single Laugh](#retrieve-a-single-laugh) - `GET /api/laughs/:id`
- [Create a Laugh](#create-a-laugh) - `POST /api/laughs`
- [Edit a Laugh](#edit-a-laugh) - `PUT /api/laughs/:id`
- [Delete a Laugh](#delete-a-laugh) - `DELETE /api/laughs/:id`

---

### Retrieve All Laughs

Retrieves all the laughs

#### `GET /api/laughs`

#### Query Parameters

Filters

| Parameter | Type     | Description                                                           | Notes                               |
| :-------- | :------- | :-------------------------------------------------------------------- | :---------------------------------- |
| `limit`   | `number` | `limit` of how many laughs can be retrieved at one time               | optional, default of 20, max of 100 |
| `cursor`  | `number` | a `cursor` for use in pagination, starting point of the list returned | optional                            |

#### Returns

Returns an array of [laugh object](#laugh-object)s if successful, and returns
an error otherwise

---

### Retrieve a Single Laugh

Retrieves a single laugh with the specified id

#### `GET /api/laughs/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the laugh to retrieve | required |

#### Returns

Returns a [laugh object](#laugh-object) if successful, and returns an error
otherwise.

---

### Create a Laugh

Creates a new laugh for the current user, **requires authentication with a
cookie**

#### `POST /api/laughs`

#### Body Parameters

| Parameter |        Type        | Description                               | Notes    |
| :-------- | :----------------: | :---------------------------------------- | :------- |
| `body`    | non-empty `string` | message `body` of the laugh being created | required |

#### Returns

Returns the created [laugh object](#laugh-object) if successful, and returns an
error otherwise.

---

### Edit a Laugh

Edits an existing laugh of the current user, **requires authentication with a
cookie**

#### `PUT /api/laughs/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the laugh to edit | required |

#### Body Parameters

| Parameter |        Type        | Description                              | Notes    |
| :-------- | :----------------: | :--------------------------------------- | :------- |
| `body`    | non-empty `string` | message `body` of the laugh being edited | required |

#### Returns

Returns the edited [laugh object](#laugh-object) if successful, and returns an
error otherwise.

---

### Delete a Laugh

Deletes an existing laugh of the current user, **requires authentication with a
cookie**

#### `DELETE /api/laughs/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the laugh to edit | required |

#### Returns

Returns a [success message](#success-message) if successful, and returns an
error otherwise.

---

## Ratings

Endpoints for the `Ratings` resource:

- [Rate a Laugh](#rate-a-laugh) - `POST /api/laughs/:id/ratings`
- [Unrate a Laugh](#unrate-a-laugh) - `DELETE /api/laughs/:id/ratings`

---

### Rate a Laugh

Creates a rating between the current user and the specified laugh that the user
has not rated yet and did not create, **requires authentication with a cookie**

#### `POST /api/laughs/:id/ratings`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `id`      | `ID` | `id` of the laugh to rate | required |

#### Returns

Returns the laugh rated as a [laugh object](#laugh-object) with the `rating` key
set to `true` if successful, and returns an error otherwise.

---

### Unrate a Laugh

Deletes a rating between the current user and the specified laugh that the user
has rated and did not create, **requires authentication with a cookie**

#### `DELETE /api/laughs/:id/ratings`

#### Path Parameters

| Parameter | Type | Description                 | Notes    |
| :-------- | :--- | :-------------------------- | :------- |
| `id`      | `ID` | `id` of the laugh to unrate | required |

#### Returns

Returns the laugh unrated as a [laugh object](#laugh-object) with the `rating`
key set to `false` if successful, and returns an error otherwise.

---

## Reviews

Endpoints for the `Reviews` resource:

- [Review a Laugh](#review-a-laugh) - `POST /api/laughs/:id/reviews`
- [Unreview a Laugh](#unreview-a-laugh) - `DELETE /api/laughs/:id/reviews`

---

### Review a Laugh

Creates a review between the current user and the specified laugh that the user
has not reviewed yet and did not create, **requires authentication with a cookie**

#### `POST /api/laughs/:id/reviews`
#### `fetch(/api/laughs/:id/reviews)`

#### Path Parameters

| Parameter | Type | Description                 | Notes    |
| :-------- | :--- | :-------------------------- | :------- |
| `id`      | `ID` | `id` of the laugh to review | required |

#### Returns

Returns the laugh reviewed as a [laugh object](#laugh-object) with the `review` key
set to `true` if successful, and returns an error otherwise.

---

### Unreview a Laugh

Deletes a review between the current user and the specified laugh that the user
has reviewed and did not create, **requires authentication with a cookie**

#### `DELETE /api/laughs/:id/reviews`
#### `fetch(/api/laughs/:id/review)`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the laugh to unreview | required |

#### Returns

Returns the laugh unreviewed as a [laugh object](#laugh-object) with the `review`
key set to `false` if successful, and returns an error otherwise.

---

## Objects

### Current User Object

```json
{
  "id": 1,
  "username": "zagreus",
  "email": "zagreus@bluebird.com"
}
```

### User Object

```json
{
  "id": 1,
  "username": "zagreus"
}
```

### Success Message

```json
{
  "message": "success"
}
```

### Laugh Object

```json
{
  "id": 41,
  "body": "Hello World!",
  "authorId": 1,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z"
}
```

### Rating Object

```json
{
  "id": 41,
  "bows": true,
  "lols": 4,
  "userId": 3,
  "laughId": 17,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z"
}
```

### Review Object

```json
{
  "id": 41,
  "body": "Hello World!",
  "userId": 1,
  "laughId": 5,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z"
}
```