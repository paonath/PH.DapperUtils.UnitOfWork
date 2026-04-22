---
title: User Authentication System
summary: JWT-based authentication with refresh tokens and role-based access control. Supports OAuth2 providers (Google, GitHub).
commit: a1b2c3d
date: 2025-01-16
branch: main
review_date: 2025-04-16
---

# User Authentication System

**Summary**: [Repeat from metadata]  
**Last Updated**: 2025-01-16 | Commit: `a1b2c3d`  
**Review Date**: 2025-04-16

## Table of Contents

### Technical
- [Technical: Architecture](#technical-architecture)
- [Technical: API Endpoints](#technical-api-endpoints)
- [Technical: Dependencies](#technical-dependencies)

### Functional
- [Functional: Login Flow](#functional-login-flow)
- [Functional: Configuration](#functional-configuration)
- [Functional: Troubleshooting](#functional-troubleshooting)

---

## Technical: Architecture

[Architecture content with mermaid diagrams]

```mermaid
graph TD
    A[Client] --> B[Auth Controller]
    B --> C[JWT Service]
    C --> D[Token Store]
```

## Technical: API Endpoints

### POST /api/auth/login
**Request**:
```json
{
  "username": "string",
  "password": "string"
}
```

**Response**:
```json
{
  "accessToken": "string",
  "refreshToken": "string",
  "expiresIn": 3600
}
```

## Technical: Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| Microsoft.AspNetCore.Authentication.JwtBearer | 8.0.0 | JWT validation |
| System.IdentityModel.Tokens.Jwt | 7.0.3 | Token generation |

---

## Functional: Login Flow

1. User enters credentials on login page
2. System validates against database
3. Upon success, JWT token is issued
4. Client stores token in secure storage
5. Subsequent requests include token in Authorization header

## Functional: Configuration

Configure in `appsettings.json`:
```json
{
  "JwtSettings": {
    "SecretKey": "your-secret-key",
    "ExpiryMinutes": 60
  }
}
```

## Functional: Troubleshooting

**Issue**: Token expired error  
**Solution**: Implement refresh token logic or increase `ExpiryMinutes`

**Issue**: 401 Unauthorized  
**Solution**: Verify token is included in `Authorization: Bearer {token}` header
