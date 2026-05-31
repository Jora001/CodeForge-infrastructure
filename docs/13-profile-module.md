# Profile Module

## Description

Extended user profile data and bookmarking: create profile view from user record, update education/skills and other fields, save other users' profiles to a favorites list.

## Location

- `src/api/http/profile-module/profile.controller.js`
- `src/api/http/profile-module/profile.service.js`
- `src/api/http/profile-module/profile.middleware.js`
- DTO: `common/dtos/user-profile.dto.js`
- Entity: `common/entity/saved_profile.entity.js`

## Access requirements

- **Prefix:** `/api/profile`
- **Authentication:** JWT (signed cookies)
- **Role:** `ROLE.USER`
- **Check:** user is not blocked

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/profile` | Create profile snapshot for `userId` |
| PUT | `/api/profile` | Update profile fields for `userId` |
| GET | `/api/profile/:userId` | Get user profile by ID |
| POST | `/api/profile/save` | Bookmark another user's profile |
| GET | `/api/profile/saved/:userId` | List saved profiles for user |

## Flow: Create → Update → Save bookmark

### Overview

Typical usage: load user as profile, enrich with education/skills, bookmark interesting profiles.

### Sequence diagram

```mermaid
sequenceDiagram
  participant Client
  participant API as ProfileController
  participant PS as ProfileService
  participant DB as PostgreSQL

  Client->>API: POST /profile userId
  API->>PS: create(userId)
  PS->>DB: User.findByPk exclude password
  API-->>Client: 200 user profile

  Client->>API: PUT /profile body
  API->>PS: update(userId fields)
  PS->>DB: User.update
  API-->>Client: 200 updated user

  Client->>API: POST /profile/save userId profileId
  API->>PS: save(userId profileId)
  PS->>DB: SavedUserProfile.findOrCreate
  API-->>Client: 201 saved record

  Client->>API: GET /profile/saved/:userId
  API->>PS: getSaved(userId)
  PS->>DB: find saved with User include
  API-->>Client: 200 list
```

### Step-by-step

1. **POST /** — Body includes `userId`. Returns user row without password (validates user exists).
2. **PUT /** — Updates allowed profile fields on `User` (education, skills, address, etc. per `UserProfileDto`).
3. **GET /:userId** — Read profile for any user id.
4. **POST /save** — `{ userId, profileId }`. Cannot save own profile. Unique pair per user.
5. **GET /saved/:userId** — All bookmarks for that user with nested `User` data.

## Request examples

### Update profile (PUT /api/profile)

```json
{
  "userId": 1,
  "education": [{ "institution": "AUA", "degree": "CS" }],
  "skill": ["Node.js", "PostgreSQL"],
  "address": "Yerevan",
  "phone": "+37410123456"
}
```

### Save profile (POST /api/profile/save)

```json
{
  "userId": 1,
  "profileId": 42
}
```

## Errors

| Condition | HTTP | Message (typical) |
|-----------|------|-------------------|
| User not found | 404/500 | `User not found` |
| Save own profile | 400 | `Cannot save your own profile` |
| Already saved | 400 | `Profile already saved` |
| DTO validation | 400 | Field-specific from `UserProfileDto` |

## Architecture

```
ProfileController
  └── ProfileService
        ├── User
        └── SavedUserProfile
  └── ProfileMiddleware
        └── UserProfileDto
```

## Related modules

- [03-user-module.md](03-user-module.md) — core user account (`/api/user`)
- [14-search-module.md](14-search-module.md) — find users to view/save
