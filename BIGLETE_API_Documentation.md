# BIGLETE SIA IM – Movie REST API

This API allows clients to retrieve and manage movies, genres, directors, actors, movie–actor relationships, and reviews using Firebase Cloud Firestore.

The local API is available at `http://localhost:4001`.

## Endpoints

### Status

GET `/`

Returns the status of the API.

```json
{"message":"SIA101 REST API Server is running!","status":"Online"}
```

### Test endpoint

GET `/api/test`

Returns `{"message":"Updated BIGLETE API is running"}`.

## Movies

### List records

GET `/api/movies`

Returns an array of all records. No authentication or query parameters are required.

### Get a single record

GET `/api/movies/:id`

Example: `GET /api/movies/movie1`. Returns the matching record or 404.

### Create a record

POST `/api/movies`

Requires authentication. Send a JSON request body.

`title` – non-empty string; `releaseYear` – integer, at least 1888. `releaseDate` is accepted as an alternative year. `description` is optional; `receivedOscar` (or `gotOscar`) defaults to false.

Example:

```http
POST /api/movies
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "title": "Inception",
  "description": "A science fiction thriller",
  "releaseYear": 2010,
  "receivedOscar": true
}
```

Returns HTTP 201 with a success message and the created record in `movie`. The server assigns the ID and authenticated `userId`.

### Update a record

PUT `/api/movies/:id` or PATCH `/api/movies/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document.

```http
PATCH /api/movies/movie1
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "title": "Inception (Updated)"
}
```

Returns HTTP 200 with a success message and the updated record in `movie`.

### Delete a record

DELETE `/api/movies/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/movies/movie1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted movie in `movie`.

## Genres

### List records

GET `/api/genres`

Returns an array of all records. No authentication or query parameters are required.

### Get a single record

GET `/api/genres/:id`

Example: `GET /api/genres/genre1`. Returns the matching record or 404.

### Create a record

POST `/api/genres`

Requires authentication. Send a JSON request body.

`genreName` and `description` – required non-empty strings.

Example:

```http
POST /api/genres
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "genreName": "Science Fiction",
  "description": "Stories involving science and technology"
}
```

Returns HTTP 201 with a success message and the created record in `data`. The server assigns the ID and authenticated `userId`.

### Update a record

PUT `/api/genres/:id` or PATCH `/api/genres/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document.

```http
PATCH /api/genres/genre1
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "description": "Speculative science and technology"
}
```

Returns HTTP 200 with a success message and the updated record in `data`.

### Delete a record

DELETE `/api/genres/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/genres/genre1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted document ID in `id`.

## Directors

### List records

GET `/api/directors`

Returns an array of all records. No authentication or query parameters are required.

### Get a single record

GET `/api/directors/:id`

Example: `GET /api/directors/director1`. Returns the matching record or 404.

### Create a record

POST `/api/directors`

Requires authentication. Send a JSON request body.

`firstName` and `lastName` – required non-empty names. `directorName` is generated automatically. When updating either name, provide both.

Example:

```http
POST /api/directors
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "firstName": "Christopher",
  "lastName": "Nolan"
}
```

Returns HTTP 201 with a success message and the created record in `data`. The server assigns the ID and authenticated `userId`.

### Update a record

PUT `/api/directors/:id` or PATCH `/api/directors/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document.

```http
PATCH /api/directors/director1
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "firstName": "Christopher",
  "lastName": "Nolan"
}
```

Returns HTTP 200 with a success message and the updated record in `data`.

### Delete a record

DELETE `/api/directors/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/directors/director1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted document ID in `id`.

## Actors

### List records

GET `/api/actors`

Returns an array of all records. No authentication or query parameters are required.

### Get a single record

GET `/api/actors/:id`

Example: `GET /api/actors/actor1`. Returns the matching record or 404.

### Create a record

POST `/api/actors`

Requires authentication. Send a JSON request body.

`firstName` and `lastName` – required non-empty names. `actorName` is generated automatically. When updating either name, provide both.

Example:

```http
POST /api/actors
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "firstName": "Leonardo",
  "lastName": "DiCaprio"
}
```

Returns HTTP 201 with a success message and the created record in `data`. The server assigns the ID and authenticated `userId`.

### Update a record

PUT `/api/actors/:id` or PATCH `/api/actors/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document.

```http
PATCH /api/actors/actor1
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "firstName": "Leonardo",
  "lastName": "DiCaprio"
}
```

Returns HTTP 200 with a success message and the updated record in `data`.

### Delete a record

DELETE `/api/actors/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/actors/actor1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted document ID in `id`.

## Movie Actors

### List records

GET `/api/movieActors`

Returns an array of all records. No authentication or query parameters are required.

### Get a single record

GET `/api/movieActors/:id`

Example: `GET /api/movieActors/movieActor1`. Returns the matching record or 404.

### Create a record

POST `/api/movieActors`

Requires authentication. Send a JSON request body.

`movieId`, `actorId`, and `movieActorId` (character name) are required. On creation, `characterName` is accepted as an alias. The stored `movieActorId` is the character name, not the document ID.

Example:

```http
POST /api/movieActors
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "movieId": "movie1",
  "actorId": "actor1",
  "characterName": "Cobb"
}
```

Returns HTTP 201 with a success message and the created record in `data`. The server assigns the ID and authenticated `userId`.

### Update a record

PUT `/api/movieActors/:id` or PATCH `/api/movieActors/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document.

```http
PATCH /api/movieActors/movieActor1
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "movieActorId": "Dom Cobb"
}
```

Returns HTTP 200 with a success message and the updated record in `data`.

### Delete a record

DELETE `/api/movieActors/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/movieActors/movieActor1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted document ID in `id`.

Alternative route prefixes: `/api/movie-actors`, `/api/movieActor`, `/api/movie_actors`. Use the document ID for lookup, update and deletion.

## Reviews

### List records

GET `/api/reviews`

Returns an array of all records. No authentication or query parameters are required.

### Get a single record

GET `/api/reviews/:id`

Example: `GET /api/reviews/review1`. Returns the matching record or 404.

### Create a record

POST `/api/reviews`

Requires authentication. Send a JSON request body.

`movieId`, `reviewerName`, `comment` – required non-empty values; `rating` – required numeric value from 0 to 10.

Example:

```http
POST /api/reviews
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "movieId": "movie1",
  "reviewerName": "John",
  "comment": "Excellent movie",
  "rating": 9
}
```

Returns HTTP 201 with a success message and the created record in `data`. The server assigns the ID and authenticated `userId`.

### Update a record

PUT `/api/reviews/:id` or PATCH `/api/reviews/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document.

```http
PATCH /api/reviews/review1
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "rating": 10,
  "comment": "Highly recommended"
}
```

Returns HTTP 200 with a success message and the updated record in `data`.

### Delete a record

DELETE `/api/reviews/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/reviews/review1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted document ID in `id`.

## API Authentication

POST `/api/auth/login`

Sign in using an existing Firebase email/password account. The request body must include `email` and `password` as strings.

```json
{
  "email": "user@example.com",
  "password": "YOUR_PASSWORD"
}
```

A successful response (HTTP 200) contains `message`, `uid`, `email`, `idToken`, `refreshToken`, and `expiresIn`. Use the returned `idToken` as the Bearer token for POST, PUT, PATCH and DELETE requests. Sign in again if the token expires. There is no registration or refresh endpoint in this API.

GET requests are public. A user can modify or delete only records whose `userId` matches their verified Firebase UID. A supplied `userId` on creation must match the signed-in user.

## Possible errors

| Status | Meaning |
|---|---|
| 400 | Missing or invalid required fields |
| 401 | Invalid login credentials, missing or expired token |
| 403 | Ownership violation or disabled account |
| 404 | Record or route not found |
| 429 | Too many login attempts |
| 500 | Internal server error |
| 502 | Firebase sign-in or connection failure |
| 503 | Firebase login configuration or token verification problem |

Errors generally contain a JSON `message`; some login errors also contain `code`.

## Local setup

1. Extract the ZIP and open the inner folder containing `package.json` in VS Code.
2. Install Node.js 20 or newer and run `npm install`.
3. Configure Firebase Authentication (enable email/password) and Cloud Firestore.
4. Place your Firebase Admin service account JSON at `credentials/serviceAccountKey.json`.
5. Set `FIREBASE_WEB_API_KEY=YOUR_FIREBASE_WEB_API_KEY` in `.env`. The key and service account must belong to the same Firebase project.
6. Run `npm start` and open `http://localhost:4001`.
7. Optionally run `node testFirestore.js` to check database connectivity.

## Testing in Postman

1. Send GET `http://localhost:4001/`.
2. Send POST `http://localhost:4001/api/auth/login` with your credentials as raw JSON.
3. Copy the returned `idToken`.
4. For write requests, select Authorization > Bearer Token and paste the token. Select Body > raw > JSON when a body is required.
5. Create a record, copy its returned `id`, then use that ID for GET, PATCH and DELETE requests.

## Implementation notes

- The six Firestore collections are `movies`, `genres`, `directors`, `actors`, `movieActors`, and `reviews`.
- IDs are generated using the first available numbered prefix (for example, `movie1`); example IDs above are illustrative, not verified existing records.
- Movie updates do not repeat the creation validation. Related record existence and cascading deletion are not enforced by the controllers.
- List endpoints do not implement pagination or filtering.
- Do not distribute `.env`, service account credentials, passwords or tokens. The uploaded archive includes a service account file; if it has been shared publicly, revoke and replace its key.
- Documentation is based on static inspection of the supplied source code. Live Firebase connectivity and endpoint responses were not tested.
