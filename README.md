# Otter Buildings API

FastAPI service for managing buildings, floors, rooms, and bounding elements
(`wall`, `window`, `door`). The HTTP contract is generated from the FastAPI
Swagger/OpenAPI definitions in `app/main.py` and `app/routers/`.

## Quick Start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open the generated documentation:

- Swagger UI: <http://localhost:8000/docs>
- ReDoc: <http://localhost:8000/redoc>
- OpenAPI JSON: <http://localhost:8000/openapi.json>

## Configuration

The API persists building aggregates through Supabase when these environment
variables are present:

```bash
export SUPABASE_URL="https://your-project.supabase.co"
export SUPABASE_KEY="service_role_or_anon_key"
```

The expected Supabase schema is stored in `supabase_schema.sql`.

Email helpers use Resend:

```bash
export RESEND_API_KEY="re_..."
export RESEND_FROM_EMAIL="Otter <noreply@example.com>"
```

The mailer, database, and user services are application helpers. They are not
currently exposed as HTTP routes in Swagger.

## API Conventions

Base URL in local development:

```text
http://localhost:8000
```

Request and response bodies are JSON.

Mutable resources include:

```json
{
  "version": 1,
  "updatedAt": "2026-05-12T11:00:00Z"
}
```

Mutating endpoints accept an optional optimistic-locking header:

```http
If-Match: "version-3"
```

If the supplied version does not match the stored resource version, the API
returns `412 Precondition Failed`:

```json
{
  "detail": {
    "status": "rejected",
    "code": "VERSION_CONFLICT",
    "message": "Resource was modified by another request"
  }
}
```

Successful mutation endpoints return a `MutationResponse`:

```json
{
  "status": "updated",
  "resource": "element",
  "id": "wall-001",
  "version": 2,
  "warnings": []
}
```

## Endpoints

```text
GET    /health

GET    /buildings
POST   /buildings
GET    /buildings/{buildingId}
PUT    /buildings/{buildingId}
PATCH  /buildings/{buildingId}
DELETE /buildings/{buildingId}

POST   /buildings/{buildingId}/floors
PATCH  /buildings/{buildingId}/floors/{floorId}
DELETE /buildings/{buildingId}/floors/{floorId}

POST   /buildings/{buildingId}/floors/{floorId}/rooms
PATCH  /buildings/{buildingId}/floors/{floorId}/rooms/{roomId}
DELETE /buildings/{buildingId}/floors/{floorId}/rooms/{roomId}

POST   /buildings/{buildingId}/floors/{floorId}/elements
PATCH  /buildings/{buildingId}/floors/{floorId}/elements/{elementId}
DELETE /buildings/{buildingId}/floors/{floorId}/elements/{elementId}
```

## Meta

### `GET /health`

Liveness probe.

Response:

```json
{
  "status": "ok"
}
```

## Buildings

### `GET /buildings`

Lists all buildings.

Response: `200 OK`

```json
[
  {
    "id": 1,
    "name": "HQ",
    "floors": [],
    "createdAt": "2026-05-12T11:00:00Z",
    "authorEmail": "owner@example.com",
    "authorComments": "Initial model",
    "version": 1,
    "updatedAt": "2026-05-12T11:00:00Z"
  }
]
```

### `POST /buildings`

Creates a building. The server assigns `id`, `version`, `createdAt`, and
`updatedAt`.

Request: `BuildingCreate`

```json
{
  "name": "HQ",
  "authorEmail": "owner@example.com",
  "authorComments": "Initial model",
  "floors": []
}
```

Response: `201 Created` with `Building`.

### `GET /buildings/{buildingId}`

Gets a single building, including its full nested floor, room, and element
graph.

Path parameters:

- `buildingId`: integer building identifier.

Response: `200 OK` with `Building`.

Errors:

- `404 Not Found` when the building does not exist.

### `PUT /buildings/{buildingId}`

Replaces a building's metadata and full floor graph.

Headers:

- Optional `If-Match: "version-N"`.

Request: `BuildingReplace`

```json
{
  "name": "HQ Replacement",
  "authorEmail": "replacement@example.com",
  "authorComments": "Full replacement",
  "floors": []
}
```

Response: `200 OK` with `MutationResponse` where `status` is `replaced`.

Errors:

- `404 Not Found`
- `412 Precondition Failed`

### `PATCH /buildings/{buildingId}`

Updates building metadata only. Omitted fields are left unchanged.

Headers:

- Optional `If-Match: "version-N"`.

Request: `BuildingPatch`

```json
{
  "name": "HQ Renovated",
  "authorComments": "Updated metadata"
}
```

Response: `200 OK` with `MutationResponse` where `status` is `updated`.

Errors:

- `404 Not Found`
- `412 Precondition Failed`

### `DELETE /buildings/{buildingId}`

Deletes a building and its nested aggregate.

Response: `200 OK` with `MutationResponse` where `status` is `deleted`.

Errors:

- `404 Not Found`

## Floors

### `POST /buildings/{buildingId}/floors`

Adds a floor to a building.

Request: `FloorCreate`

```json
{
  "id": "floor-001",
  "name": "Ground Floor",
  "levelIndex": 0,
  "elements": [],
  "rooms": []
}
```

Response: `201 Created` with `MutationResponse`.

Errors:

- `404 Not Found` when the building does not exist.
- `409 Conflict` with code `FLOOR_ID_EXISTS` when the floor already exists.

### `PATCH /buildings/{buildingId}/floors/{floorId}`

Updates floor fields. Omitted fields are left unchanged.

Headers:

- Optional `If-Match: "version-N"`.

Request: `FloorPatch`

```json
{
  "name": "Level 01",
  "levelIndex": 1
}
```

Response: `200 OK` with `MutationResponse`.

Errors:

- `404 Not Found`
- `412 Precondition Failed`

### `DELETE /buildings/{buildingId}/floors/{floorId}`

Deletes a floor from a building.

Response: `200 OK` with `MutationResponse`.

Errors:

- `404 Not Found`

## Rooms

### `POST /buildings/{buildingId}/floors/{floorId}/rooms`

Adds a room to a floor.

Request: `RoomCreate`

```json
{
  "id": "room-001",
  "name": "Kitchen 1",
  "type": "kitchen",
  "perimeter": [
    {
      "kind": "polyline",
      "points": [
        { "x": 0, "y": 0 },
        { "x": 4, "y": 0 },
        { "x": 4, "y": 4 },
        { "x": 0, "y": 4 },
        { "x": 0, "y": 0 }
      ]
    }
  ],
  "area": 16
}
```

Response: `201 Created` with `MutationResponse`.

Errors:

- `404 Not Found`
- `409 Conflict` with code `ROOM_ID_EXISTS`.

### `PATCH /buildings/{buildingId}/floors/{floorId}/rooms/{roomId}`

Updates room fields.

Headers:

- Optional `If-Match: "version-N"`.

Request: `RoomPatch`

```json
{
  "name": "Main Kitchen",
  "type": "kitchen",
  "area": 16
}
```

Response: `200 OK` with `MutationResponse`.

Errors:

- `404 Not Found`
- `412 Precondition Failed`

### `DELETE /buildings/{buildingId}/floors/{floorId}/rooms/{roomId}`

Deletes a room from a floor.

Response: `200 OK` with `MutationResponse`.

Errors:

- `404 Not Found`

## Elements

### `POST /buildings/{buildingId}/floors/{floorId}/elements`

Adds a bounding element to a floor. Supported `kind` values are:

- `wall`
- `window`
- `door`

Request: `ElementCreate`

Wall example:

```json
{
  "id": "wall-001",
  "kind": "wall",
  "bounds": [
    {
      "kind": "line",
      "start": { "x": 0, "y": 0 },
      "end": { "x": 5, "y": 0 }
    }
  ],
  "thickness": 0.2,
  "fireRatingMinutes": 60
}
```

Door example:

```json
{
  "id": "door-001",
  "kind": "door",
  "bounds": [
    {
      "kind": "line",
      "start": { "x": 1, "y": 0 },
      "end": { "x": 2, "y": 0 }
    }
  ],
  "swing": {
    "kind": "arc",
    "start": { "x": 1, "y": 0 },
    "length": { "x": 0, "y": 1 },
    "angle": 90
  },
  "directionDegrees": 90
}
```

Response: `201 Created` with `MutationResponse`.

Errors:

- `404 Not Found`
- `409 Conflict` with code `ELEMENT_ID_EXISTS`.

### `PATCH /buildings/{buildingId}/floors/{floorId}/elements/{elementId}`

Updates element fields. Element `kind` cannot be changed after creation.

Headers:

- Optional `If-Match: "version-N"`.

Request: `ElementPatch`

```json
{
  "bounds": [
    {
      "kind": "line",
      "start": { "x": 0, "y": 0 },
      "end": { "x": 6, "y": 0 }
    }
  ],
  "fireRatingMinutes": 90,
  "thickness": 0.25,
  "hostElementId": "wall-host"
}
```

Door-only patch fields:

```json
{
  "swing": {
    "kind": "arc",
    "start": { "x": 1, "y": 0 },
    "length": { "x": 0, "y": 1 },
    "angle": 90
  },
  "directionDegrees": 90
}
```

Response: `200 OK` with `MutationResponse`.

Errors:

- `400 Bad Request` when `swing` or `directionDegrees` is supplied for a non-door element.
- `404 Not Found`
- `412 Precondition Failed`

### `DELETE /buildings/{buildingId}/floors/{floorId}/elements/{elementId}`

Deletes an element from a floor.

Response: `200 OK` with `MutationResponse`.

Errors:

- `404 Not Found`

## Schemas

### Geometry

`Position2D`

```json
{
  "x": 1.0,
  "y": 2.5
}
```

`LineCurve`

```json
{
  "kind": "line",
  "start": { "x": 0, "y": 0 },
  "end": { "x": 5, "y": 0 }
}
```

`PolylineCurve`

```json
{
  "kind": "polyline",
  "points": [
    { "x": 0, "y": 0 },
    { "x": 4, "y": 0 },
    { "x": 4, "y": 4 }
  ]
}
```

`ArcCurve`

```json
{
  "kind": "arc",
  "start": { "x": 1, "y": 0 },
  "length": { "x": 0, "y": 1 },
  "angle": 90
}
```

### Occupancy Types

Allowed room `type` values:

- `office`
- `hall`
- `restroom`
- `kitchen`

### Building

```json
{
  "id": 1,
  "name": "HQ",
  "floors": [],
  "createdAt": "2026-05-12T11:00:00Z",
  "authorEmail": "owner@example.com",
  "authorComments": "Initial model",
  "version": 1,
  "updatedAt": "2026-05-12T11:00:00Z"
}
```

### Floor

```json
{
  "id": "floor-001",
  "name": "Ground Floor",
  "levelIndex": 0,
  "elements": [],
  "rooms": [],
  "shafts": [],
  "stairs": [],
  "columns": [],
  "version": 1,
  "updatedAt": "2026-05-12T11:00:00Z"
}
```

### Room

```json
{
  "id": "room-001",
  "name": "Kitchen",
  "type": "kitchen",
  "perimeter": [],
  "area": 16,
  "version": 1,
  "updatedAt": "2026-05-12T11:00:00Z"
}
```

### Wall / Window / Door

Common element fields:

```json
{
  "id": "wall-001",
  "kind": "wall",
  "bounds": [],
  "fireRatingMinutes": 60,
  "thickness": 0.2,
  "hostElementId": null,
  "version": 1,
  "updatedAt": "2026-05-12T11:00:00Z"
}
```

Door adds:

```json
{
  "kind": "door",
  "swing": {
    "kind": "arc",
    "start": { "x": 1, "y": 0 },
    "length": { "x": 0, "y": 1 },
    "angle": 90
  },
  "directionDegrees": 90
}
```

## Development

Run tests:

```bash
pip install -r requirements-dev.txt
pytest -q
```

The test suite uses an offline fake Supabase client and mocked mailer calls, so
it does not require real Supabase or Resend credentials.
