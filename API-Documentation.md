# API Documentation

## Authentication
All endpoints except `/api/auth/login` require JWT token in header:
```
Authorization: Bearer <token>
```

## Endpoints

### Authentication

#### POST /api/auth/login
**Description:** User login

**Request:**
```json
{
  "email": "worker@factory.com",
  "password": "password123"
}
```

**Response (200):**
```json
{
  "token": "eyJhbGc...",
  "user": {
    "id": 1,
    "name": "John Worker",
    "role": "WORKER"
  }
}
```

---

### Issues

#### POST /api/issues
**Description:** Submit new issue

**Request:**
```json
{
  [Fill in your JSON structure]
}
```

**Response (201):**
```json
{
  [Fill in your JSON structure]
}
```

---

#### GET /api/issues
[Continue pattern for all endpoints...]

---

### Tasks

#### POST /api/tasks
[Fill in...]

#### PUT /api/tasks/{id}/assign
[Fill in...]

#### PUT /api/tasks/{id}/complete
[Fill in...]

## Error Responses

### 400 Bad Request
```json
{
  "error": "Validation failed",
  "details": ["Field 'description' is required"]
}
```

### 401 Unauthorized
```json
{
  "error": "Invalid or expired token"
}
```

### 500 Internal Server Error
```json
{
  "error": "Internal server error"
}
```
