# BIGLETE SIA IM – Movie REST API

This API allows clients to retrieve and manage movies, genres, directors, actors, movie–actor relationships, and reviews using Firebase Cloud Firestore.

The local API is available at `http://localhost:4001`.

## Table of Contents

- [Endpoints](#endpoints)
  - [Status](#status)
  - [Test endpoint](#test-endpoint)
- [Movies](#movies)
  - [List of movies](#list-of-movies)
  - [Get a single movie](#get-a-single-movie)
  - [Create a movie](#create-a-movie)
  - [Update a movie](#update-a-movie)
  - [Delete a movie](#delete-a-movie)
- [Genres](#genres)
  - [List of genres](#list-of-genres)
  - [Get a single genre](#get-a-single-genre)
  - [Create a genre](#create-a-genre)
  - [Update a genre](#update-a-genre)
  - [Delete a genre](#delete-a-genre)
- [Directors](#directors)
  - [List of directors](#list-of-directors)
  - [Get a single director](#get-a-single-director)
  - [Create a director](#create-a-director)
  - [Update a director](#update-a-director)
  - [Delete a director](#delete-a-director)
- [Actors](#actors)
  - [List of actors](#list-of-actors)
  - [Get a single actor](#get-a-single-actor)
  - [Create a actor](#create-a-actor)
  - [Update a actor](#update-a-actor)
  - [Delete a actor](#delete-a-actor)
- [Movie Actors](#movie-actors)
  - [List of movie actors](#list-of-movie-actors)
  - [Get a single movie actor relationship](#get-a-single-movie-actor-relationship)
  - [Create a movie actor relationship](#create-a-movie-actor-relationship)
  - [Update a movie actor relationship](#update-a-movie-actor-relationship)
  - [Delete a movie actor relationship](#delete-a-movie-actor-relationship)
- [Reviews](#reviews)
  - [List of reviews](#list-of-reviews)
  - [Get a single review](#get-a-single-review)
  - [Create a review](#create-a-review)
  - [Update a review](#update-a-review)
  - [Delete a review](#delete-a-review)
- [API Authentication](#api-authentication)
- [Possible errors](#possible-errors)
- [Technologies used](#technologies-used)
- [Project structure](#project-structure)
- [Local setup](#local-setup)
- [Testing in Postman](#testing-in-postman)
- [GitHub submission](#github-submission)
- [Implementation notes](#implementation-notes)
- [Examination requirements checklist](#examination-requirements-checklist)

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

### List of movies

GET `/api/movies`

Returns an array of all records. No authentication or query parameters are required.

### Get a single movie

GET `/api/movies/:id`

Example: `GET /api/movies/movie1`. Returns the matching record or 404.

### Create a movie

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

### Update a movie

PUT `/api/movies/:id` or PATCH `/api/movies/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document. This is the behavior of this implementation, not the usual full-replacement semantics of PUT.

```http
PATCH /api/movies/movie1
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "title": "Inception (Updated)"
}
```

Returns HTTP 200 with a success message and the updated record in `movie`.

### Delete a movie

DELETE `/api/movies/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/movies/movie1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted movie in `movie`.

## Genres

### List of genres

GET `/api/genres`

Returns an array of all records. No authentication or query parameters are required.

### Get a single genre

GET `/api/genres/:id`

Example: `GET /api/genres/genre1`. Returns the matching record or 404.

### Create a genre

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

### Update a genre

PUT `/api/genres/:id` or PATCH `/api/genres/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document. This is the behavior of this implementation, not the usual full-replacement semantics of PUT.

```http
PATCH /api/genres/genre1
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "description": "Speculative science and technology"
}
```

Returns HTTP 200 with a success message and the updated record in `data`.

### Delete a genre

DELETE `/api/genres/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/genres/genre1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted document ID in `id`.

## Directors

### List of directors

GET `/api/directors`

Returns an array of all records. No authentication or query parameters are required.

### Get a single director

GET `/api/directors/:id`

Example: `GET /api/directors/director1`. Returns the matching record or 404.

### Create a director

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

### Update a director

PUT `/api/directors/:id` or PATCH `/api/directors/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document. This is the behavior of this implementation, not the usual full-replacement semantics of PUT.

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

### Delete a director

DELETE `/api/directors/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/directors/director1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted document ID in `id`.

## Actors

### List of actors

GET `/api/actors`

Returns an array of all records. No authentication or query parameters are required.

### Get a single actor

GET `/api/actors/:id`

Example: `GET /api/actors/actor1`. Returns the matching record or 404.

### Create a actor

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

### Update a actor

PUT `/api/actors/:id` or PATCH `/api/actors/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document. This is the behavior of this implementation, not the usual full-replacement semantics of PUT.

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

### Delete a actor

DELETE `/api/actors/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/actors/actor1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted document ID in `id`.

## Movie Actors

### List of movie actors

GET `/api/movieActors`

Returns an array of all records. No authentication or query parameters are required.

### Get a single movie actor relationship

GET `/api/movieActors/:id`

Example: `GET /api/movieActors/movieActor1`. Returns the matching record or 404.

### Create a movie actor relationship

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

### Update a movie actor relationship

PUT `/api/movieActors/:id` or PATCH `/api/movieActors/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document. This is the behavior of this implementation, not the usual full-replacement semantics of PUT.

```http
PATCH /api/movieActors/movieActor1
Authorization: Bearer <YOUR ID TOKEN>
Content-Type: application/json

{
  "movieActorId": "Dom Cobb"
}
```

Returns HTTP 200 with a success message and the updated record in `data`.

### Delete a movie actor relationship

DELETE `/api/movieActors/:id`

Requires authentication and record ownership. The request body can be empty.

```http
DELETE /api/movieActors/movieActor1
Authorization: Bearer <YOUR ID TOKEN>
```

Returns HTTP 200 with a success message and the deleted document ID in `id`.

Alternative route prefixes: `/api/movie-actors`, `/api/movieActor`, `/api/movie_actors`. Use the document ID for lookup, update and deletion.

## Reviews

### List of reviews

GET `/api/reviews`

Returns an array of all records. No authentication or query parameters are required.

### Get a single review

GET `/api/reviews/:id`

Example: `GET /api/reviews/review1`. Returns the matching record or 404.

### Create a review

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

### Update a review

PUT `/api/reviews/:id` or PATCH `/api/reviews/:id`

Requires authentication and record ownership. Both methods merge supplied fields rather than replacing the entire document. This is the behavior of this implementation, not the usual full-replacement semantics of PUT.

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

### Delete a review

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

## Technologies used

- Node.js – JavaScript runtime.
- Express.js – REST API framework.
- Firebase Admin SDK – Firestore access and token verification.
- Firebase Authentication – email/password sign-in.
- CORS – cross-origin request support.
- Postman – API testing.

## Project structure

```text
BIGLETE_SIA/
├── configuration/    # Firebase initialization
├── controllers/      # CRUD logic
├── middleware/       # Authentication
├── routes/           # HTTP endpoints
├── credentials/      # Local private key (not committed)
├── .env              # Local configuration (not committed)
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
├── testFirestore.js
└── README.md
```

## Local setup

### Dependencies

| Package | Version in package.json | Purpose |
|---|---|---|
| express | ^5.3.0 | HTTP routing |
| firebase-admin | ^14.5.1 | Firestore and token verification |
| cors | ^2.8.6 | Cross-origin requests |

### Installation and environment configuration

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
5. Create a record, copy its returned `id`, then use that ID for GET, PATCH, PUT and DELETE requests. Verify changes with GET and the Firestore console.
6. Test a protected endpoint with a valid token, an invalid token, and no token. Invalid and missing tokens should be rejected.
7. Capture the method, URL, authorization type (redact the token), request body, status code and response for each test.

Example successful POST response (illustrative):

```json
{
  "message": "Movie created successfully",
  "movie": {
    "movieId": "movie1",
    "title": "Inception",
    "description": "A science fiction thriller",
    "releaseYear": 2010,
    "receivedOscar": true,
    "userId": "EXAMPLE_UID",
    "id": "movie1"
  }
}
```

Example ownership error (HTTP 403):

```json
{
  "message": "userId must match the signed-in user"
}
```

### Authentication test cases

Use POST `/api/movies` with the same valid JSON body for each test. Omit `userId` so the server assigns the authenticated UID.

```json
{"title":"Inception","releaseYear":2010,"description":"A science fiction thriller","receivedOscar":false}
```

| Scenario | Authorization | Expected status |
|---|---|---|
| Valid token | Bearer token returned by login | 201 |
| Invalid token | Bearer invalid123 | 401 |
| Missing token | No Auth; remove Authorization header | 401 |

Invalid token response:

```json
{"message":"Invalid or expired Firebase token"}
```

Missing token response:

```json
{"message":"Authentication required"}
```

### CRUD demonstration and evidence

Use the ID returned by POST in place of `:id`. Use a disposable record owned by your account.

| Test | Method and endpoint | Body | Expected status | Verification |
|---|---|---|---|---|
| List | GET /api/movies | None | 200 | Inspect array |
| Create | POST /api/movies | JSON above | 201 | Check new Firestore document |
| Read | GET /api/movies/:id | None | 200 | Inspect record |
| Partial update | PATCH /api/movies/:id | `{"rating":9}` | 200 | GET and Firestore show rating |
| Update | PUT /api/movies/:id | `{"title":"Inception","releaseYear":2010,"rating":8.8,"receivedOscar":false}` | 200 | GET and Firestore show changes |
| Delete | DELETE /api/movies/:id | None | 200 | GET returns 404; document absent |

PUT and PATCH both merge fields in the supplied implementation. These are expected results, not completed tests.

For each test capture a screenshot of the method, URL, authorization configuration (hide token), request body, status code and response. Capture Firestore before and after writes. Never include passwords or unredacted tokens in evidence.

## GitHub submission

Include the source code, package files, `.gitignore` and this README. Do not upload private credentials or installed dependencies. Ensure `.gitignore` includes:

```gitignore
node_modules/
.env
credentials/
```

If uploading manually through GitHub, exclude these files yourself. Submit the repository link to your instructor.

## Implementation notes

- The six Firestore collections are `movies`, `genres`, `directors`, `actors`, `movieActors`, and `reviews`.
- IDs are generated using the first available numbered prefix (for example, `movie1`); example IDs above are illustrative, not verified existing records.
- Movie updates do not repeat the creation validation. Related record existence and cascading deletion are not enforced by the controllers.
- List endpoints do not implement pagination or filtering.
- Do not distribute `.env`, service account credentials, passwords or tokens. The uploaded archive includes a service account file; if it has been shared publicly, revoke and replace its key.
- Documentation is based on static inspection of the supplied source code. Live Firebase connectivity and endpoint responses were not tested.


## Examination requirements checklist

Based on the supplied examination rubric. Check items only after completing and verifying them.

### Part A – REST API implementation, authentication and Postman testing (70 points)

- [ ] Express REST API integrated with Firebase Firestore using Firebase Admin SDK (15).
- [ ] Bearer Token Authentication using Firebase Authentication; valid, invalid and missing token scenarios demonstrated (15).
- [ ] GET and POST demonstrated in Postman (15).
- [ ] PATCH, PUT and DELETE demonstrated, including database verification (15).
- [ ] Complete Postman evidence showing methods, endpoints, authorization headers, status codes and results submitted (10).

### Part B – GitHub documentation and project submission (30 points)

- [ ] GitHub repository created and complete Express REST API source code uploaded (5).
- [ ] README.md includes overview, technologies and project structure (5).
- [ ] Installation, dependencies, environment configuration and setup documented (5).
- [ ] All endpoints, HTTP methods, authentication and sample request/response formats documented (10).
- [ ] Sensitive credentials excluded and actual GitHub repository link submitted (5).

Repository link: replace this line with your actual GitHub repository URL before submission.
