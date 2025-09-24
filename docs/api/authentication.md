# Authentication API

This document describes all authentication-related API endpoints.

## Overview

The Authentication API provides endpoints for user registration, login, logout, and session management.

## Endpoints

### POST /auth/register

Register a new user account.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1234567890"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "phone": "+1234567890",
      "createdAt": "2024-01-01T00:00:00Z",
      "emailVerified": false
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "refresh_token_123"
  },
  "message": "User registered successfully"
}
```

**Error Responses:**
- `400` - Invalid request data
- `409` - Email already exists
- `422` - Validation error

**Example Usage:**
```javascript
const response = await fetch('/api/v1/auth/register', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    email: 'user@example.com',
    password: 'securePassword123',
    firstName: 'John',
    lastName: 'Doe'
  })
});

const data = await response.json();
```

### POST /auth/login

Authenticate user and return access token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "emailVerified": true
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "refresh_token_123",
    "expiresIn": 3600
  },
  "message": "Login successful"
}
```

**Error Responses:**
- `400` - Invalid credentials
- `401` - Authentication failed
- `422` - Validation error

**Example Usage:**
```javascript
const response = await fetch('/api/v1/auth/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    email: 'user@example.com',
    password: 'securePassword123'
  })
});

const data = await response.json();
if (data.success) {
  localStorage.setItem('token', data.data.token);
}
```

### POST /auth/logout

Logout user and invalidate token.

**Headers:**
```http
Authorization: Bearer <token>
```

**Response:**
```json
{
  "success": true,
  "message": "Logout successful"
}
```

**Example Usage:**
```javascript
const response = await fetch('/api/v1/auth/logout', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`
  }
});
```

### POST /auth/refresh

Refresh access token using refresh token.

**Request Body:**
```json
{
  "refreshToken": "refresh_token_123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "new_refresh_token_123",
    "expiresIn": 3600
  },
  "message": "Token refreshed successfully"
}
```

### POST /auth/forgot-password

Send password reset email.

**Request Body:**
```json
{
  "email": "user@example.com"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Password reset email sent"
}
```

### POST /auth/reset-password

Reset password using reset token.

**Request Body:**
```json
{
  "token": "reset_token_123",
  "password": "newSecurePassword123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Password reset successfully"
}
```

### GET /auth/me

Get current user information.

**Headers:**
```http
Authorization: Bearer <token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "phone": "+1234567890",
      "emailVerified": true,
      "createdAt": "2024-01-01T00:00:00Z",
      "lastLoginAt": "2024-01-01T12:00:00Z"
    }
  }
}
```

### POST /auth/verify-email

Verify email address using verification token.

**Request Body:**
```json
{
  "token": "verification_token_123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Email verified successfully"
}
```

## Authentication Flow

### 1. User Registration
```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant A as API
    
    U->>C: Submit registration form
    C->>A: POST /auth/register
    A->>A: Validate data
    A->>A: Create user account
    A->>C: Return user + token
    C->>U: Show success message
```

### 2. User Login
```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant A as API
    
    U->>C: Submit login credentials
    C->>A: POST /auth/login
    A->>A: Validate credentials
    A->>A: Generate tokens
    A->>C: Return user + tokens
    C->>U: Redirect to dashboard
```

## Security Considerations

1. **Password Requirements:**
   - Minimum 8 characters
   - At least one uppercase letter
   - At least one lowercase letter
   - At least one number
   - At least one special character

2. **Token Security:**
   - Access tokens expire in 1 hour
   - Refresh tokens expire in 30 days
   - Tokens are JWT-based with RS256 signing

3. **Rate Limiting:**
   - Login attempts: 5 per minute per IP
   - Registration: 3 per hour per IP
   - Password reset: 3 per hour per email

## Error Codes

| Code | Description |
|------|-------------|
| `INVALID_CREDENTIALS` | Email or password is incorrect |
| `EMAIL_ALREADY_EXISTS` | Email is already registered |
| `INVALID_TOKEN` | Token is invalid or expired |
| `TOKEN_EXPIRED` | Token has expired |
| `EMAIL_NOT_VERIFIED` | Email address not verified |
| `ACCOUNT_LOCKED` | Account is locked due to too many failed attempts |
| `WEAK_PASSWORD` | Password doesn't meet requirements |