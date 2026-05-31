# Projects Module

## Description

Company job projects with positions and application workflow. Supports multipart project images, nested positions on create, and accept/reject recruitment flow. Authorization is enforced in **service layer** (not `roleMiddleware` on gateway).

## Location

- `src/api/http/project-module/project.controller.js`
- `src/api/http/project-module/project.service.js`
- `src/api/http/project-module/project.middleware.js`
- DTOs: `create_project.dto.js`, `update_project.dto.js`, `create_position.dto.js`, `update_position.dto.js`, `apply_position.dto.js`
- Entities: `project.entity.js`, `position_per_project.entity.js`, `user_position.entity.js`

## Access requirements

- **Prefix:** `/api/projects`
- **Authentication:** JWT + not blocked
- **Role:** No gateway `roleMiddleware` — uses `req.user` + `BusinessClient.permission === WRITE` or `ROLE.ADMIN`

### Write access rules

| Actor | Can manage project/positions/applications |
|-------|----------------------------------------|
| `ROLE.ADMIN` | Any company |
| Business client with `WRITE` on project's `companyId` | That company only |
| Other users | Read projects for linked companies; can **apply** to positions |

`PERMISSIONS`: `READ`, `WRITE` (see `common/constants/constants.js`).

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/projects` | List projects (filtered by access) |
| GET | `/api/projects/:id` | Project details + positions |
| POST | `/api/projects` | Create project (multipart + optional positions JSON) |
| PUT | `/api/projects/:id` | Update project |
| DELETE | `/api/projects/:id` | Delete project |
| GET | `/api/projects/:projectId/positions` | List positions |
| GET | `/api/projects/:projectId/positions/:positionId` | Single position |
| POST | `/api/projects/:projectId/positions` | Add position |
| PUT | `/api/projects/:projectId/positions/:positionId` | Update position |
| DELETE | `/api/projects/:projectId/positions/:positionId` | Delete position |
| POST | `/api/projects/:projectId/positions/:positionId/apply` | Submit application (CV) |
| PATCH | `/api/projects/applications/:applicationId/accept` | Accept application |
| PATCH | `/api/projects/applications/:applicationId/reject` | Reject application |

## Flow: Recruitment (apply → accept/reject)

### Overview

1. Company user with `WRITE` creates project and positions.  
2. Applicant submits CV for a position (`status: pending`).  
3. Company manager accepts or rejects.

### Sequence diagram

```mermaid
sequenceDiagram
  participant Admin as Company WRITE user
  participant Applicant
  participant API as ProjectsController
  participant SVC as ProjectsService
  participant DB as PostgreSQL

  Admin->>API: POST /projects multipart
  API->>SVC: create assertWriteAccessForCompany
  SVC->>DB: INSERT project positions

  Applicant->>API: POST /projects/:id/positions/:posId/apply
  API->>SVC: applyToPosition cv
  SVC->>DB: INSERT user_positions status pending
  API-->>Applicant: 201 application

  Admin->>API: PATCH /applications/:id/accept
  API->>SVC: acceptApplication
  SVC->>SVC: assertWriteAccessForProject
  SVC->>DB: UPDATE status accepted
  API-->>Admin: 200 application with user

  alt reject
    Admin->>API: PATCH /applications/:id/reject
    SVC->>DB: UPDATE status rejected
  end
```

### Step-by-step — apply

1. Authenticated user calls apply with body `{ cv: { ... } }` (`ApplyPositionDto`).
2. Verify position exists for `projectId`.
3. `UserPosition.create({ userId, positionId, cv, status: "pending" })`.
4. Unique constraint on user+position → **409** `Already applied for this position`.

### Step-by-step — accept / reject

1. Load application with position and project.
2. `assertWriteAccessForProject` — ADMIN or `WRITE` business client for `companyId`.
3. Status must be `pending`; else **400** `Application is not pending`.
4. Update to `accepted` or `rejected`; return application with user (password excluded) and position.

## Flow: Create project (multipart)

### Overview

`POST /api/projects` uses `multipart/form-data` with optional image and `positions` as JSON array string.

### Fields (form-data)

| Field | Required | Description |
|-------|----------|-------------|
| `title` | Yes | Project title |
| `companyId` | Yes | Company FK |
| `description` | No | Text |
| `schedule` | No | Schedule |
| `jobType` | No | Job type |
| `positions` | No | JSON array of position objects |
| `image` | No | Image file (uploaded to `/uploads`) |

Invalid `positions` JSON → **400** `positions must be valid JSON` or `positions must be a JSON array`.

## Application statuses

| Status | Meaning |
|--------|---------|
| `pending` | Awaiting review |
| `accepted` | Approved by company |
| `rejected` | Declined by company |

## Errors

| Condition | HTTP | Message |
|-----------|------|---------|
| Project not found | 404 | `Project not found` |
| Position not found | 404 | `Position not found` |
| Application not found | 404 | `Application not found` |
| No write access | 403 | `Forbidden` |
| No company on project | 400 | `Project has no company assigned` |
| Duplicate apply | 409 | `Already applied for this position` |
| Not pending | 400 | `Application is not pending` |
| Invalid positions JSON | 400 | `positions must be valid JSON`, `positions must be a JSON array`, or `positions[i] requires positionName string` — see [00-error-reference.md](00-error-reference.md) |

## Architecture

```
ProjectsController
  └── ProjectsService
        ├── Project / PositionPerProject / UserPosition
        └── BusinessClient (permission checks)
  └── ProjectValidationMiddleware
```

## Related modules

- [05-busines-client-module.md](05-busines-client-module.md) — `WRITE` permission to manage projects
- [07-companies-module.md](07-companies-module.md) — companies
- [01-api-gateway.md](01-api-gateway.md) — projects mount without role middleware
