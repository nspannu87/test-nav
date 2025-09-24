# API Documentation

This directory contains comprehensive documentation for all public APIs in the project.

## API Overview

The project provides a RESTful API with the following main categories:

- **Authentication APIs** - User login, registration, and session management
- **Data APIs** - CRUD operations for core entities
- **Utility APIs** - Helper functions and utilities
- **Integration APIs** - Third-party service integrations

## API Structure

```
/api/
├── README.md              # This file
├── authentication.md      # Auth endpoints
├── data.md               # Data management endpoints
├── utilities.md          # Utility functions
├── integrations.md       # Third-party integrations
└── schemas/              # API schemas and types
    ├── user.md
    ├── product.md
    └── common.md
```

## Base URL

All API endpoints are relative to the base URL:
```
https://api.example.com/v1
```

## Authentication

Most API endpoints require authentication. Include the authentication token in the request header:

```http
Authorization: Bearer <your-token>
```

## Response Format

All API responses follow a consistent format:

### Success Response
```json
{
  "success": true,
  "data": {
    // Response data here
  },
  "message": "Operation completed successfully",
  "timestamp": "2024-01-01T00:00:00Z"
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      // Additional error details
    }
  },
  "timestamp": "2024-01-01T00:00:00Z"
}
```

## HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | OK - Request successful |
| 201 | Created - Resource created successfully |
| 400 | Bad Request - Invalid request parameters |
| 401 | Unauthorized - Authentication required |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource not found |
| 422 | Unprocessable Entity - Validation error |
| 500 | Internal Server Error - Server error |

## Rate Limiting

API requests are rate limited to prevent abuse:

- **Authenticated requests**: 1000 requests per hour
- **Unauthenticated requests**: 100 requests per hour

Rate limit headers are included in responses:
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

## Pagination

List endpoints support pagination with the following parameters:

- `page` - Page number (default: 1)
- `limit` - Items per page (default: 20, max: 100)
- `sort` - Sort field and direction (e.g., `created_at:desc`)

Pagination metadata is included in list responses:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "pages": 5,
    "has_next": true,
    "has_prev": false
  }
}
```

## Error Handling

The API uses standard HTTP status codes and provides detailed error information:

### Common Error Codes

| Code | Description |
|------|-------------|
| `VALIDATION_ERROR` | Request validation failed |
| `AUTHENTICATION_REQUIRED` | Authentication token missing or invalid |
| `INSUFFICIENT_PERMISSIONS` | User lacks required permissions |
| `RESOURCE_NOT_FOUND` | Requested resource doesn't exist |
| `DUPLICATE_RESOURCE` | Resource already exists |
| `RATE_LIMIT_EXCEEDED` | Too many requests |

## SDKs and Libraries

Official SDKs are available for:

- **JavaScript/Node.js** - `npm install @example/api-client`
- **Python** - `pip install example-api-client`
- **Go** - `go get github.com/example/api-client`
- **PHP** - `composer require example/api-client`

## API Versioning

The API uses URL-based versioning:
- Current version: `v1`
- Version is included in the base URL
- Breaking changes will result in a new version

## Changelog

See [API Changelog](./changelog.md) for version history and breaking changes.

## Support

For API support:
- **Documentation**: Check the specific endpoint documentation
- **Examples**: See [Usage Examples](../examples/)
- **Issues**: Report bugs via GitHub Issues
- **Contact**: api-support@example.com