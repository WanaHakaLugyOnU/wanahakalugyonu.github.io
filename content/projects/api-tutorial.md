---
title: "Fishing Tracker API Tutorial"
date: 2026-11-27
description: "How to use the Laravel Fishing Trip and Catch Tracking REST API"
draft: false
---

# Fishing Tracker REST API Tutorial

## Overview

The Fishing Tracker API allows users to create, view, update, and delete fishing trips and their associated catches.

Originally developed using PHP and PDO for ASE 230 Project 1, the API was rebuilt using Laravel 13, Eloquent ORM, MySQL 8.0, and Laravel Sanctum.

The application provides 10 CRUD endpoints and two additional endpoints for authentication.

## Changes from Project 1

| Project 1 | Project 2 |
|---|---|
| PHP and PDO | Laravel 13 and Eloquent ORM |
| Custom routing | Laravel API routes and controllers |
| Manually written SQL queries | Eloquent models and relationships |
| Static Bearer tokens | Laravel Sanctum tokens |
| SQL schema initialization | Laravel migrations and seeders |
| Manually configured environment | Docker Compose and `setup.sh` |

## API Base URL

When running locally with Docker:

```text
http://localhost:8000/api
```

All API requests should include:

```text
Accept: application/json
```

Requests containing JSON should also include:

```text
Content-Type: application/json
```

## Available Endpoints

| # | Method | Endpoint | Authentication |
|---|---|---|---|
| 1 | GET | `/api/trips` | Public |
| 2 | GET | `/api/trips/{id}` | Public |
| 3 | POST | `/api/trips` | Bearer token |
| 4 | PUT | `/api/trips/{id}` | Public |
| 5 | DELETE | `/api/trips/{id}` | Bearer token |
| 6 | GET | `/api/catches` | Public |
| 7 | GET | `/api/catches/{id}` | Public |
| 8 | POST | `/api/catches` | Public |
| 9 | PUT | `/api/catches/{id}` | Public |
| 10 | DELETE | `/api/catches/{id}` | Public |
| – | POST | `/api/login` | Public |
| – | POST | `/api/logout` | Bearer token |

## Authentication

Laravel Sanctum provides token-based authentication.

The demo account is:

- **Email:** `fishing@example.com`
- **Password:** `Fishing123!`

These credentials are intended for local classroom testing.

### Login: POST /api/login

```bash
curl -i -X POST http://localhost:8000/api/login \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"email":"fishing@example.com","password":"Fishing123!"}'
```

Expected status: **200 OK**

Example response:

```json
{
  "message": "Login successful",
  "token": "1|example-token-value",
  "token_type": "Bearer"
}
```

The token value above is illustrative.

To capture a token in a Bash variable:

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/login \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"email":"fishing@example.com","password":"Fishing123!"}' \
  | python3 -c 'import sys,json; print(json.load(sys.stdin)["token"])')
```

Use the token in protected requests:

```text
Authorization: Bearer YOUR_TOKEN
```

Missing, invalid, or revoked tokens return **401 Unauthorized**.

---

## Fishing Trip Endpoints

### 1. GET /api/trips

Retrieves all fishing trips.

**Request:**

```bash
curl -i http://localhost:8000/api/trips \
  -H "Accept: application/json"
```

**Expected status:** 200 OK

**Example response from the seeded database:**

```json
[
  {
    "id": 1,
    "location": "East Fork Lake",
    "trip_date": "2026-10-12",
    "weather": "Sunny",
    "notes": "Bass fishing near the shoreline"
  },
  {
    "id": 2,
    "location": "Caesar Creek Lake",
    "trip_date": "2026-10-19",
    "weather": "Cloudy",
    "notes": "Fishing near submerged structure"
  }
]
```

### 2. GET /api/trips/{id}

Retrieves one fishing trip by its ID.

**Request:**

```bash
curl -i http://localhost:8000/api/trips/1 \
  -H "Accept: application/json"
```

**Expected status:** 200 OK

**Example response:**

```json
{
  "id": 1,
  "location": "East Fork Lake",
  "trip_date": "2026-10-12",
  "weather": "Sunny",
  "notes": "Bass fishing near the shoreline"
}
```

If the trip does not exist, the API returns **404 Not Found**.

### 3. POST /api/trips

Creates a fishing trip.

**Authentication:** Required.

**Request:**

```bash
curl -i -X POST http://localhost:8000/api/trips \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "location": "Test Lake",
    "trip_date": "2026-11-27",
    "weather": "Sunny",
    "notes": "New fishing trip"
  }'
```

**Expected status:** 201 Created

**Example response:**

```json
{
  "message": "Trip created successfully",
  "id": 3
}
```

The generated ID may differ.

Attempting to create a trip without authentication returns **401 Unauthorized**.

Invalid or missing required fields return **422 Unprocessable Content** when the request is authenticated.

### 4. PUT /api/trips/{id}

Updates an existing fishing trip.

**Request:**

```bash
curl -i -X PUT http://localhost:8000/api/trips/3 \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "location": "Updated Test Lake",
    "trip_date": "2026-11-27",
    "weather": "Cloudy",
    "notes": "Updated trip details"
  }'
```

**Expected status:** 200 OK

**Example response:**

```json
{
  "message": "Trip updated successfully",
  "id": 3
}
```

Retrieve the trip again with `GET /api/trips/3` to verify the updated values.

A nonexistent trip returns **404 Not Found**.

### 5. DELETE /api/trips/{id}

Deletes a fishing trip.

**Authentication:** Required.

**Request:**

```bash
curl -i -X DELETE http://localhost:8000/api/trips/3 \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN"
```

**Expected status:** 200 OK

**Example response:**

```json
{
  "message": "Trip deleted successfully",
  "id": 3
}
```

The API will not delete a trip that still contains catches. Attempting this returns **409 Conflict**.

Missing or invalid authentication returns **401 Unauthorized**.

---

## Fishing Catch Endpoints

Each fishing catch belongs to a trip through the `trip_id` foreign key.

For the following examples, trip ID `1` must exist in the database.

### 6. GET /api/catches

Retrieves all recorded catches.

**Request:**

```bash
curl -i http://localhost:8000/api/catches \
  -H "Accept: application/json"
```

**Expected status:** 200 OK

**Example response structure:**

```json
[
  {
    "id": 1,
    "trip_id": 1,
    "species": "Largemouth Bass",
    "weight": 2.5,
    "length": 16,
    "notes": "Caught near the shoreline"
  }
]
```

The example above illustrates the catch fields; actual records and values depend on the database.

### 7. GET /api/catches/{id}

Retrieves a catch by its ID.

**Request:**

```bash
curl -i http://localhost:8000/api/catches/1 \
  -H "Accept: application/json"
```

**Expected status:** 200 OK if catch ID `1` exists.

**Example response:**

```json
{
  "id": 1,
  "trip_id": 1,
  "species": "Largemouth Bass",
  "weight": 2.5,
  "length": 16,
  "notes": "Caught near the shoreline"
}
```

This is an illustrative catch record; actual values depend on the database.

A nonexistent catch returns **404 Not Found**.

### 8. POST /api/catches

Creates a catch associated with an existing fishing trip.

**Request:**

```bash
curl -i -X POST http://localhost:8000/api/catches \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "trip_id": 1,
    "species": "Saugeye",
    "weight": 2.5,
    "length": 15,
    "notes": "Caught using live bait"
  }'
```

**Expected status:** 201 Created

**Example response:**

```json
{
  "message": "Catch created successfully",
  "id": 4
}
```

The generated ID may differ.

The referenced trip must exist.

### 9. PUT /api/catches/{id}

Updates an existing fishing catch.

**Request:**

```bash
curl -i -X PUT http://localhost:8000/api/catches/4 \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "species": "Crappie",
    "weight": 1.25,
    "length": 12,
    "notes": "Updated catch information"
  }'
```

**Expected status:** 200 OK if catch ID `4` exists.

**Example response:**

```json
{
  "message": "Catch updated successfully",
  "id": 4
}
```

The updated values can be verified with `GET /api/catches/4`.

### 10. DELETE /api/catches/{id}

Deletes a fishing catch.

**Request:**

```bash
curl -i -X DELETE http://localhost:8000/api/catches/4 \
  -H "Accept: application/json"
```

**Expected status:** 200 OK if catch ID `4` exists.

**Example response:**

```json
{
  "message": "Catch deleted successfully",
  "id": 4
}
```

After deleting the catch, it no longer appears in the catches collection.

Deleting all catches associated with a trip allows the parent trip to be deleted.

---

## Logout: POST /api/logout

Revokes the current Sanctum token.

**Request:**

```bash
curl -i -X POST http://localhost:8000/api/logout \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN"
```

**Expected status:** 200 OK

**Example response:**

```json
{
  "message": "Logout successful"
}
```

Once the token is revoked, attempting to use it again on a protected endpoint returns **401 Unauthorized**.

## Database Design

### trips

| Column | Description |
|---|---|
| `id` | Primary key |
| `location` | Fishing location |
| `trip_date` | Date of fishing trip |
| `weather` | Weather conditions |
| `notes` | Additional trip information |

### catches

| Column | Description |
|---|---|
| `id` | Primary key |
| `trip_id` | Foreign key referencing `trips.id` |
| `species` | Fish species |
| `weight` | Fish weight |
| `length` | Fish length |
| `notes` | Additional catch information |

Laravel Eloquent defines a one-to-many relationship between fishing trips and catches.

The `personal_access_tokens` table stores Sanctum authentication tokens.

## HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 | Successful retrieval, update, deletion, or logout |
| 201 | Resource successfully created |
| 401 | Missing, invalid, or revoked token |
| 404 | Trip or catch not found |
| 409 | Attempted deletion of a trip that contains catches |
| 422 | Submitted data failed validation |

## Testing

The API was tested using both automated Bash/cURL requests and a browser-based HTML test client.

### Automated cURL Tests

From the `code/` directory:

```bash
bash test_curl.sh
```

Verified results:

```text
TEST SUMMARY
Passed: 23
Failed: 0
```

### Browser Test Client

Open the following address while Docker is running:

http://localhost:8000/test_client.html

The browser test client runs JavaScript `fetch()` requests and compares expected HTTP status codes with the actual responses.

Verified results: **22 passed, 0 failed**.

## Additional Documentation

See the [Docker Deployment Guide](/projects/docker-deployment/) for instructions on installing and running the application with Docker Compose, PHP-FPM, MySQL, and NGINX.
