---
name: "api-design"
description: "Design robust, scalable APIs with clear contracts, versioning, and error handling"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [backend, api, rest, graphql, design, contracts]
    category: backend-development
    related_skills: [data-model, performance-optimization]
---

# API Design Skill

Design APIs that are intuitive, maintainable, and forward-compatible. Define clear contracts between client and server.

## When This Skill Activates

Use this skill when the user:
- Asks to design a REST or GraphQL API
- Needs endpoint specifications and request/response schemas
- Wants guidance on error handling and status codes
- Needs an API versioning strategy
- Wants to audit an existing API for issues

## REST API Design Principles

### Resource-Oriented URLs

```
GOOD:
  GET /users              (list users)
  POST /users             (create user)
  GET /users/{id}         (get user)
  PUT /users/{id}         (update user)
  DELETE /users/{id}      (delete user)
  GET /users/{id}/posts   (user's posts)

BAD:
  GET /getUsers           (action-oriented, not resource)
  POST /createUser        (same)
  GET /updateUser         (same)
```

### HTTP Methods & Semantics

| Method | Purpose | Idempotent | Safe |
|--------|---------|-----------|------|
| GET | Retrieve resource | Yes | Yes |
| POST | Create resource | No | No |
| PUT | Replace resource | Yes | No |
| PATCH | Partial update | No | No |
| DELETE | Remove resource | Yes | No |

### HTTP Status Codes

| Code | Meaning | Use Case |
|------|---------|----------|
| 200 | OK | Request successful |
| 201 | Created | Resource created |
| 204 | No Content | Success, no response body |
| 400 | Bad Request | Invalid input |
| 401 | Unauthorized | Auth required |
| 403 | Forbidden | Auth OK, but not allowed |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | State conflict (e.g., duplicate) |
| 500 | Server Error | Unrecoverable error |

## API Design Template

```markdown
# API: [ApiName]

## Authentication
- Type: [JWT, OAuth, API Key, etc]
- Location: [Header, Query, etc]
- Example: Authorization: Bearer <token>

## Base URL
https://api.example.com/v1

## Endpoints

### GET /users
Retrieve all users with pagination.

**Query Parameters**
| Param | Type | Default | Description |
|-------|------|---------|-------------|
| page | int | 1 | Page number |
| limit | int | 20 | Results per page |
| sort | string | -created_at | Sort field |

**Response (200)**
\`\`\`json
{
  "data": [
    {
      "id": "123",
      "name": "John Doe",
      "email": "john@example.com",
      "created_at": "2024-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150
  }
}
\`\`\`

**Error (401)**
\`\`\`json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Missing or invalid token"
  }
}
\`\`\`

### POST /users
Create a new user.

**Request**
\`\`\`json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "secure-password-hash"
}
\`\`\`

**Validation**
- name: required, string, 1-255 chars
- email: required, valid email format, unique
- password: required, min 8 chars, must include uppercase, number, special char

**Response (201)**
\`\`\`json
{
  "id": "456",
  "name": "Jane Doe",
  "email": "jane@example.com",
  "created_at": "2024-01-15T10:30:00Z"
}
\`\`\`

**Error (400)**
\`\`\`json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      {
        "field": "email",
        "message": "Email already in use"
      }
    ]
  }
}
\`\`\`

## Versioning Strategy

- URL versioning: /v1/, /v2/ (explicit, easy to maintain multiple versions)
- Header versioning: X-API-Version: 2 (cleaner URLs, but less obvious to browsers)
- Deprecation timeline: Support N-1 versions for 6 months, then sunset

## Rate Limiting

- Limit: 1000 requests per hour per user
- Headers:
  - X-RateLimit-Limit: 1000
  - X-RateLimit-Remaining: 950
  - X-RateLimit-Reset: 1640000000 (Unix timestamp)

## Error Handling

All errors return JSON with:
- error.code: Machine-readable error identifier
- error.message: Human-readable message
- error.details: (optional) Array of field-level errors

Codes:
- VALIDATION_ERROR (400): Input validation failed
- UNAUTHORIZED (401): Missing/invalid auth
- FORBIDDEN (403): Auth OK, but action not allowed
- NOT_FOUND (404): Resource doesn't exist
- CONFLICT (409): State conflict
- RATE_LIMITED (429): Too many requests
- INTERNAL_ERROR (500): Server error

## Pagination Strategy

For list endpoints, always implement pagination:
- Default: page=1, limit=20
- Max limit: 100 (prevent abuse)
- Include total count for client convenience
- Use cursor-based pagination for large datasets

## Testing Checklist

- [ ] All endpoints have documented request/response schemas
- [ ] Error responses are consistent and helpful
- [ ] Rate limiting is implemented and tested
- [ ] Auth checks are enforced on protected endpoints
- [ ] Pagination works correctly (edge cases: page 0, limit > max)
- [ ] Versioning strategy is clear (breaking changes bump version)
- [ ] API is backward compatible (old clients still work)
```

## Common API Patterns

### Pagination (Offset)
```json
GET /users?page=2&limit=20
{
  "data": [...],
  "pagination": { "page": 2, "limit": 20, "total": 500 }
}
```

### Filtering
```json
GET /users?role=admin&status=active
```

### Bulk Operations
```json
POST /users/bulk-delete
{ "ids": [1, 2, 3] }
```

### Webhooks (for async notifications)
```json
POST https://customer.example.com/webhook
{
  "event": "order.completed",
  "data": { "order_id": "123", "total": 99.99 },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

## Avoid Common Pitfalls

- ❌ Inconsistent status codes (sometimes 400 for errors, sometimes 200)
- ❌ No pagination (endpoint returns 1M results, crashes client)
- ❌ Silent failures (request succeeds but data is wrong)
- ❌ Breaking changes in minor versions
- ❌ Unversioned APIs (hard to deprecate features)
- ❌ Leaking internal errors to clients
