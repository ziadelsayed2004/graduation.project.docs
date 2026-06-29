# Digital Twin Cybersecurity Platform  
## Backend Bridge API & Team Handoff Document

> **Document Type:** Backend/API integration handoff  
> **Backend Stack:** Node.js + Express + MongoDB  
> **Frontend Stack:** Flutter  
> **Security Source:** Wazuh Server API + Wazuh Indexer API  
> **Main Concept:** The backend acts as a secure Bridge API between Wazuh, MongoDB, and the Flutter Digital Twin dashboard.

---

## Interactive Table of Contents

- [1. Project Summary](#1-project-summary)
- [2. Core Architecture](#2-core-architecture)
- [3. Main Responsibility Split](#3-main-responsibility-split)
  - [3.1 Backend Track](#31-backend-track)
  - [3.2 Frontend Track](#32-frontend-track)
  - [3.3 SOC / Wazuh Track](#33-soc--wazuh-track)
  - [3.4 Cloud / Deployment Track](#34-cloud--deployment-track)
- [4. Backend Bridge API Concept](#4-backend-bridge-api-concept)
- [5. Data Sources and Ownership](#5-data-sources-and-ownership)
- [6. Backend Workflow From Wazuh to Flutter](#6-backend-workflow-from-wazuh-to-flutter)
- [7. MongoDB Collections](#7-mongodb-collections)
- [8. Backend Folder Structure](#8-backend-folder-structure)
- [9. Environment Variables](#9-environment-variables)
- [10. Main Backend Implementation Phases](#10-main-backend-implementation-phases)
- [11. API Contract for Flutter](#11-api-contract-for-flutter)
  - [11.1 Authentication APIs](#111-authentication-apis)
  - [11.2 Dashboard APIs](#112-dashboard-apis)
  - [11.3 Agents / Devices APIs](#113-agents--devices-apis)
  - [11.4 Alerts APIs](#114-alerts-apis)
  - [11.5 Incidents APIs](#115-incidents-apis)
  - [11.6 Digital Twin APIs](#116-digital-twin-apis)
  - [11.7 Reports APIs](#117-reports-apis)
  - [11.8 Sync / System APIs](#118-sync--system-apis)
- [12. Socket.IO Realtime Contract](#12-socketio-realtime-contract)
- [13. Wazuh Integration Plan](#13-wazuh-integration-plan)
- [14. Action Handling Rules](#14-action-handling-rules)
- [15. Frontend Handoff Package](#15-frontend-handoff-package)
- [16. What Backend Receives From Other Tracks](#16-what-backend-receives-from-other-tracks)
- [17. Postman Testing Plan](#17-postman-testing-plan)
- [18. Error Response Standard](#18-error-response-standard)
- [19. Security Standards](#19-security-standards)
- [20. Demo Scenario](#20-demo-scenario)
- [21. Final Delivery Checklist](#21-final-delivery-checklist)
- [22. References](#22-references)

---

# 1. Project Summary

The project is a **Digital Twin Cybersecurity Platform**.

The platform visualizes a company's infrastructure as a digital twin and connects it to a real cybersecurity monitoring source.

The system should be able to:

- Display servers, PCs, routers, switches, and cloud assets.
- Show device status: active, disconnected, pending, or never connected.
- Show security alerts and attack severity.
- Allow SOC analysts to investigate incidents.
- Map real devices from Wazuh to virtual objects in the Flutter dashboard.
- Store normalized data in MongoDB before exposing it to the frontend.
- Provide clean APIs and realtime updates for Flutter.

The backend is not just a simple CRUD API.  
It is the **central integration layer** between:

```text
Wazuh
MongoDB
Flutter
SOC workflows
Reports
Realtime dashboard
```


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 2. Core Architecture

```mermaid
flowchart TD
    A[Endpoints / Servers / PCs / Routers] --> B[Wazuh Agents]
    B --> C[Wazuh Manager]
    C --> D[Wazuh Indexer]
    C --> E[Wazuh Server API]
    D --> F[Wazuh Indexer API]

    E --> G[Node.js Backend Bridge API]
    F --> G

    G --> H[MongoDB]
    G --> I[Socket.IO Realtime Layer]
    G --> J[REST APIs]

    J --> K[Flutter Digital Twin Dashboard]
    I --> K

    H --> G
```

## Main Rule

Flutter should **never** connect directly to Wazuh.

Flutter talks only to:

```text
Node.js Backend API
Socket.IO Realtime Gateway
```

Wazuh credentials, tokens, certificates, and raw queries stay inside the backend only.


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 3. Main Responsibility Split

This section defines responsibilities by technical track, not by individual names.

---

## 3.1 Backend Track

### Main Goal

Build the **Bridge API** that connects Wazuh with MongoDB and exposes clean APIs to Flutter.

### Backend Responsibilities

- Build Node.js + Express API.
- Connect to MongoDB.
- Build app authentication using JWT.
- Build role-based access control.
- Connect to Wazuh Server API.
- Connect to Wazuh Indexer API.
- Sync Wazuh agents into MongoDB.
- Sync Wazuh alerts into MongoDB.
- Normalize Wazuh data into frontend-friendly format.
- Store digital twin metadata:
  - building
  - room
  - virtual device node
  - device position
  - criticality
  - local display name
- Provide dashboard summary APIs.
- Provide device APIs.
- Provide alert APIs.
- Provide incident APIs.
- Provide report APIs.
- Provide Socket.IO realtime events.
- Log all sensitive actions.
- Prepare Postman collection.
- Prepare `.env.example`.
- Prepare API documentation.

### Backend Outputs

Backend must deliver:

- Running API server.
- MongoDB schema.
- REST API contract.
- Socket.IO event contract.
- Postman collection.
- API documentation.
- Sample response JSONs.
- Deployment instructions.
- Test credentials for frontend.
- Error response standard.
- Demo-ready seed data if Wazuh is not available during frontend testing.

---

## 3.2 Frontend Track

### Main Goal

Build the Flutter Digital Twin dashboard and consume backend APIs only.

### Frontend Responsibilities

- Login screen.
- Dashboard screen.
- Digital Twin visualization screen.
- Agents/devices screen.
- Device details screen.
- Alerts screen.
- Alert details screen.
- Incident management screen.
- Reports screen.
- Realtime UI updates using Socket.IO.
- Filters, pagination, and search UI.
- Display backend error messages properly.
- Use the API contract provided by backend.
- Use mock data only until backend endpoints are available, then switch to real API.

### Frontend Should Not

- Connect directly to Wazuh.
- Store Wazuh credentials.
- Query Wazuh Indexer.
- Execute Wazuh actions directly.
- Depend on raw Wazuh response structure.

---

## 3.3 SOC / Wazuh Track

### Main Goal

Prepare the cybersecurity environment that produces real alerts and real agent data.

### SOC / Wazuh Responsibilities

- Deploy Wazuh Manager.
- Deploy Wazuh Indexer.
- Deploy Wazuh Dashboard.
- Install Wazuh agents on lab machines.
- Prepare test endpoints:
  - Windows machine
  - Linux machine
  - Server machine
  - Optional router/firewall logs
- Configure detection rules.
- Simulate attacks.
- Generate sample alerts.
- Provide Wazuh API access to backend.
- Provide Wazuh Indexer access to backend.
- Provide test agent IDs.
- Provide sample alert types:
  - brute force
  - port scanning
  - malware-like behavior
  - privilege escalation
  - unauthorized login
- Validate that alerts appear in Wazuh before backend sync.

### SOC / Wazuh Outputs

SOC track should deliver to backend:

- Wazuh Manager URL.
- Wazuh API username/password or service account.
- Wazuh Indexer URL.
- Wazuh Indexer username/password or token method.
- TLS certificate handling notes.
- List of test agents.
- List of detection rules.
- Attack simulation steps.
- Sample alerts for testing.
- Expected alert fields.

---

## 3.4 Cloud / Deployment Track

### Main Goal

Prepare a secure environment to host and test the platform.

### Cloud / Deployment Responsibilities

- Prepare server or cloud VM.
- Deploy backend.
- Deploy MongoDB or MongoDB Atlas.
- Configure environment variables.
- Secure network access.
- Configure firewall/security groups.
- Prepare backups.
- Prepare logging.
- Prepare monitoring.
- Prepare Docker deployment if needed.
- Provide public/private URLs for testing.

### Cloud / Deployment Outputs

Cloud track should deliver:

- Backend base URL.
- MongoDB connection string.
- Deployment guide.
- Firewall rules.
- TLS/HTTPS setup.
- Backup plan.
- Server access method.
- Log location.
- Restart commands.


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 4. Backend Bridge API Concept

The backend works as a bridge between Wazuh and Flutter.

## Why Bridge API?

Because Wazuh responses are designed for security operations, not directly for a Flutter dashboard.

The backend should:

1. Fetch data from Wazuh.
2. Normalize the data.
3. Store it in MongoDB.
4. Add app-specific metadata.
5. Expose clean APIs to Flutter.
6. Emit realtime events when data changes.
7. Execute sensitive actions safely.
8. Keep an audit trail.

## Backend Must Hide

- Wazuh credentials.
- Wazuh JWT tokens.
- Wazuh raw indexer queries.
- Internal service URLs.
- Raw SSL/certificate details.
- Internal error stack traces.

## Backend Must Expose

- Simple JSON responses.
- Stable API routes.
- Clean error messages.
- Pagination.
- Filters.
- Search.
- Role-based actions.
- Realtime updates.


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 5. Data Sources and Ownership

## Wazuh Owns

Wazuh is the source of truth for:

- Agent registration.
- Agent connection status.
- Security alerts.
- Wazuh rules.
- MITRE mappings.
- Vulnerability data.
- Security event timestamps.
- Raw security logs.
- Manager statistics.

## MongoDB Owns

MongoDB is the source of truth for app-level data:

- Platform users.
- Roles and permissions.
- Digital twin buildings.
- Digital twin rooms.
- Virtual device positions.
- Device local display metadata.
- Incident workflow.
- Analyst notes.
- Report records.
- Action requests.
- Audit logs.
- Frontend-ready cached dashboard data.

## Important Rule

Do not treat MongoDB as a full replacement for Wazuh.

MongoDB is a **read model and application database**.

```text
Wazuh = Security Source
MongoDB = Application + Dashboard Source
Backend = Bridge + Normalizer + Action Gateway
Flutter = Visualization + User Interaction
```


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 6. Backend Workflow From Wazuh to Flutter

## Agents Sync Flow

```mermaid
sequenceDiagram
    participant Job as Backend Sync Job
    participant Wazuh as Wazuh Server API
    participant DB as MongoDB
    participant Socket as Socket.IO
    participant Flutter as Flutter Dashboard

    Job->>Wazuh: GET /agents
    Wazuh-->>Job: Raw agents response
    Job->>Job: Normalize agents
    Job->>DB: Upsert agents
    Job->>Socket: Emit agents.updated
    Socket-->>Flutter: Updated device status
```

## Alerts Sync Flow

```mermaid
sequenceDiagram
    participant Job as Backend Sync Job
    participant Indexer as Wazuh Indexer API
    participant DB as MongoDB
    participant Socket as Socket.IO
    participant Flutter as Flutter Dashboard

    Job->>Indexer: Search wazuh-alerts*
    Indexer-->>Job: Raw alerts
    Job->>Job: Normalize alerts
    Job->>DB: Insert/Upsert alerts
    Job->>Socket: Emit alert.created
    Socket-->>Flutter: New alert notification
```

## Action Flow

```mermaid
sequenceDiagram
    participant Flutter
    participant Backend
    participant DB as MongoDB
    participant Wazuh as Wazuh Server API

    Flutter->>Backend: POST /agents/:id/restart
    Backend->>Backend: Check JWT + RBAC
    Backend->>DB: Create pending action_request
    Backend->>Wazuh: PUT /agents/:id/restart
    Wazuh-->>Backend: Wazuh response
    Backend->>DB: Update action status
    Backend-->>Flutter: Clean action result
```


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 7. MongoDB Collections

## Required Collections

```text
users
roles
agents
agent_inventory
agent_metrics
alerts
incidents
incident_notes
vulnerabilities
digital_twin_buildings
digital_twin_rooms
digital_twin_nodes
sync_jobs
action_requests
action_logs
reports
notifications
```

---

## agents Collection

```js
{
  _id: ObjectId,
  wazuhAgentId: "001",
  name: "Windows-Server-01",
  ip: "192.168.1.10",
  os: {
    name: "Windows Server",
    version: "2022",
    platform: "windows"
  },
  status: "active",
  groups: ["default", "windows"],
  lastKeepAlive: ISODate,

  type: "server",
  criticality: "high",

  buildingId: ObjectId,
  roomId: ObjectId,
  position: {
    x: 120,
    y: 300,
    z: 0
  },

  riskScore: 82,
  lastAlertAt: ISODate,

  rawWazuh: {},
  lastSyncedAt: ISODate,
  createdAt: ISODate,
  updatedAt: ISODate
}
```

---

## alerts Collection

```js
{
  _id: ObjectId,
  wazuhAlertId: "alert-unique-id",
  timestamp: ISODate,

  agent: {
    id: "001",
    name: "Windows-Server-01",
    ip: "192.168.1.10"
  },

  rule: {
    id: "5710",
    level: 10,
    description: "Possible brute force attack"
  },

  severity: "high",
  attackType: "brute_force",

  source: {
    ip: "10.0.0.5",
    user: "admin"
  },

  destination: {
    ip: "192.168.1.10"
  },

  mitre: ["T1110"],

  status: "new",
  assignedTo: null,
  incidentId: null,

  rawWazuh: {},
  createdAt: ISODate,
  updatedAt: ISODate
}
```

---

## incidents Collection

```js
{
  _id: ObjectId,
  title: "Brute force attempt on Windows Server",
  description: "Multiple failed login attempts detected.",
  severity: "high",
  status: "open",

  relatedAlertIds: [ObjectId],
  affectedAgentIds: [ObjectId],

  assignedTo: ObjectId,
  createdBy: ObjectId,

  timeline: [
    {
      type: "created",
      message: "Incident created from alert",
      at: ISODate,
      by: ObjectId
    }
  ],

  closedAt: null,
  createdAt: ISODate,
  updatedAt: ISODate
}
```

---

## digital_twin_nodes Collection

```js
{
  _id: ObjectId,
  agentId: ObjectId,
  wazuhAgentId: "001",

  label: "Main Server",
  nodeType: "server",

  buildingId: ObjectId,
  roomId: ObjectId,

  position: {
    x: 120,
    y: 300,
    z: 0
  },

  visualState: {
    status: "active",
    riskLevel: "high",
    color: "#FF4D4D"
  },

  createdAt: ISODate,
  updatedAt: ISODate
}
```

---

## action_requests Collection

```js
{
  _id: ObjectId,

  type: "restart_agent",
  targetType: "agent",
  targetId: "001",

  requestedBy: ObjectId,
  status: "pending",

  wazuhRequest: {
    method: "PUT",
    endpoint: "/agents/001/restart"
  },

  wazuhResponse: null,
  error: null,

  createdAt: ISODate,
  executedAt: null
}
```


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 8. Backend Folder Structure

```text
src/
  app.js
  server.js

  config/
    env.js
    db.js
    cors.js
    socket.js

  lib/
    wazuh/
      wazuhServerClient.js
      wazuhIndexerClient.js
      wazuhAuthService.js
      wazuhMappers.js
      wazuhErrors.js

  modules/
    auth/
      auth.routes.js
      auth.controller.js
      auth.service.js
      user.model.js

    agents/
      agent.model.js
      agent.routes.js
      agent.controller.js
      agent.service.js
      agent.sync.js
      agent.mapper.js

    alerts/
      alert.model.js
      alert.routes.js
      alert.controller.js
      alert.service.js
      alert.sync.js
      alert.mapper.js

    incidents/
      incident.model.js
      incidentNote.model.js
      incident.routes.js
      incident.controller.js
      incident.service.js

    twin/
      building.model.js
      room.model.js
      twinNode.model.js
      twin.routes.js
      twin.controller.js
      twin.service.js

    actions/
      actionRequest.model.js
      actionLog.model.js
      action.routes.js
      action.controller.js
      action.service.js

    reports/
      report.model.js
      report.routes.js
      report.controller.js
      report.service.js

    dashboard/
      dashboard.routes.js
      dashboard.controller.js
      dashboard.service.js

  jobs/
    syncAgents.job.js
    syncAlerts.job.js
    syncVulnerabilities.job.js
    syncInventory.job.js

  sockets/
    index.js
    events.js

  middlewares/
    auth.middleware.js
    rbac.middleware.js
    error.middleware.js
    validate.middleware.js
    rateLimit.middleware.js

  utils/
    ApiError.js
    ApiResponse.js
    pagination.js
    logger.js
```


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 9. Environment Variables

```env
# App
NODE_ENV=development
PORT=5000
API_PREFIX=/api/v1
APP_NAME=Digital Twin Cybersecurity Platform

# MongoDB
MONGODB_URI=mongodb://localhost:27017/digital_twin_security

# JWT
JWT_ACCESS_SECRET=change_me
JWT_REFRESH_SECRET=change_me
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# CORS
FRONTEND_ORIGIN=http://localhost:3000

# Wazuh Server API
WAZUH_MANAGER_URL=https://localhost:55000
WAZUH_API_USERNAME=wazuh-api-user
WAZUH_API_PASSWORD=wazuh-api-password
WAZUH_API_REJECT_UNAUTHORIZED=false

# Wazuh Indexer API
WAZUH_INDEXER_URL=https://localhost:9200
WAZUH_INDEXER_USERNAME=admin
WAZUH_INDEXER_PASSWORD=admin-password
WAZUH_INDEXER_REJECT_UNAUTHORIZED=false

# Sync Intervals
AGENTS_SYNC_INTERVAL_SECONDS=60
ALERTS_SYNC_INTERVAL_SECONDS=20
VULNERABILITIES_SYNC_INTERVAL_SECONDS=900
INVENTORY_SYNC_INTERVAL_SECONDS=900

# Reports
REPORTS_STORAGE_PATH=storage/reports

# Logging
LOG_LEVEL=debug
```

## Environment Rules

- Never commit real `.env`.
- Commit only `.env.example`.
- Use strong secrets in production.
- Do not expose Wazuh credentials to Flutter.
- Use HTTPS in deployed environments.
- `REJECT_UNAUTHORIZED=false` is allowed only in local lab mode.


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 10. Main Backend Implementation Phases

---

## Phase 1 — Project Setup

### Goal

Create the backend base project.

### Tasks

- Initialize Node.js project.
- Install Express.
- Install Mongoose.
- Install JWT dependencies.
- Install validation library.
- Install Socket.IO.
- Add dotenv configuration.
- Add logger.
- Add global error handler.
- Add health check route.

### Deliverables

- Running Express server.
- Connected MongoDB.
- Basic `/health` endpoint.
- Clean folder structure.

---

## Phase 2 — Authentication and RBAC

### Goal

Secure backend APIs.

### Tasks

- Create user model.
- Create register endpoint.
- Create login endpoint.
- Create refresh token endpoint.
- Create logout endpoint.
- Add password hashing.
- Add JWT access token.
- Add JWT refresh token.
- Add role-based middleware.

### Roles

```text
admin
soc_analyst
viewer
```

### Deliverables

- Auth APIs.
- Protected routes.
- Role permissions.

---

## Phase 3 — Wazuh Client Layer

### Goal

Create internal clients for Wazuh.

### Tasks

- Build `wazuhServerClient`.
- Build `wazuhIndexerClient`.
- Build token authentication service.
- Cache Wazuh JWT token.
- Handle token expiration.
- Handle TLS configuration.
- Standardize Wazuh errors.
- Add Wazuh health check.

### Deliverables

- Backend can authenticate with Wazuh.
- Backend can call Wazuh Server API.
- Backend can query Wazuh Indexer API.
- Backend can report Wazuh connection status.

---

## Phase 4 — Agents Sync

### Goal

Fetch Wazuh agents and store them in MongoDB.

### Tasks

- Call Wazuh `/agents`.
- Normalize agent data.
- Upsert agents into MongoDB.
- Keep local metadata unchanged during sync.
- Add manual sync endpoint.
- Add scheduled sync job.
- Add agent status summary.

### Deliverables

- `GET /api/v1/agents`
- `GET /api/v1/agents/:id`
- `POST /api/v1/agents/sync`
- Dashboard can show active/disconnected devices.

---

## Phase 5 — Alerts Sync

### Goal

Fetch alerts from Wazuh Indexer and store them in MongoDB.

### Tasks

- Query `wazuh-alerts*`.
- Normalize alerts.
- Map rule level to severity.
- Extract agent information.
- Extract source IP and destination IP if available.
- Extract MITRE mapping if available.
- Avoid duplicate alerts.
- Add scheduled sync job.
- Emit realtime event when new alert is created.

### Severity Mapping

```text
rule.level >= 12 => critical
rule.level >= 9  => high
rule.level >= 6  => medium
rule.level >= 3  => low
else             => info
```

### Deliverables

- `GET /api/v1/alerts`
- `GET /api/v1/alerts/:id`
- `POST /api/v1/alerts/sync`
- Socket event: `alert.created`

---

## Phase 6 — Dashboard APIs

### Goal

Provide frontend-ready dashboard data.

### Tasks

- Count total agents.
- Count agents by status.
- Count alerts by severity.
- Generate alert timeline.
- Generate top risky agents.
- Generate top rules.
- Calculate risk score.

### Deliverables

- `GET /api/v1/dashboard/summary`
- `GET /api/v1/dashboard/agent-status`
- `GET /api/v1/dashboard/alerts-severity`
- `GET /api/v1/dashboard/alerts-timeline`
- `GET /api/v1/dashboard/top-rules`
- `GET /api/v1/dashboard/top-attacked-agents`

---

## Phase 7 — Digital Twin APIs

### Goal

Map real Wazuh agents to virtual dashboard objects.

### Tasks

- Create building model.
- Create room model.
- Create twin node model.
- Link Wazuh agent to virtual node.
- Store x/y/z position.
- Store visual state.
- Return graph format to frontend.

### Deliverables

- `GET /api/v1/twin/overview`
- `GET /api/v1/twin/buildings`
- `POST /api/v1/twin/buildings`
- `POST /api/v1/twin/rooms`
- `PATCH /api/v1/twin/devices/:agentId/position`
- `GET /api/v1/twin/graph`

---

## Phase 8 — Incidents

### Goal

Allow analysts to investigate alerts.

### Tasks

- Create incident from alert.
- Assign incident.
- Add notes.
- Update status.
- Close incident.
- Link alerts to incidents.
- Build incident timeline.

### Deliverables

- `GET /api/v1/incidents`
- `POST /api/v1/incidents`
- `GET /api/v1/incidents/:id`
- `PATCH /api/v1/incidents/:id`
- `POST /api/v1/incidents/:id/notes`
- `POST /api/v1/incidents/:id/assign`
- `POST /api/v1/incidents/:id/close`

---

## Phase 9 — Actions and Audit Logs

### Goal

Execute sensitive actions through backend safely.

### Supported Initial Actions

- Restart Wazuh agent.
- Delete Wazuh agent.
- Mark alert as acknowledged.
- Create incident from alert.

### Tasks

- Create action request before execution.
- Validate user role.
- Call Wazuh API.
- Store Wazuh response.
- Mark action success/failed/partial.
- Store audit log.
- Return clean result to frontend.

### Deliverables

- `POST /api/v1/agents/:id/restart`
- `DELETE /api/v1/agents/:id`
- `GET /api/v1/actions`
- `GET /api/v1/actions/:id`

---

## Phase 10 — Reports

### Goal

Generate reports for the project demo.

### Report Types

- Security summary report.
- Asset inventory report.
- Incident report.
- Alerts report.

### Deliverables

- `GET /api/v1/reports/security-summary`
- `GET /api/v1/reports/asset-inventory`
- `GET /api/v1/reports/incidents`
- `POST /api/v1/reports/generate-pdf`
- `GET /api/v1/reports/:id/download`

---

## Phase 11 — Testing and Documentation

### Goal

Make backend easy to test and easy to integrate.

### Tasks

- Add Postman collection.
- Add Swagger/OpenAPI docs.
- Add sample frontend responses.
- Add seed data.
- Add README.
- Add `.env.example`.
- Add integration notes.
- Add common errors section.

### Deliverables

- Postman collection.
- API documentation.
- Frontend handoff file.
- Test user credentials.
- Demo data.


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 11. API Contract for Flutter

## Base URL

```text
http://localhost:5000/api/v1
```

Production/staging URL will be provided by deployment track.

---

## 11.1 Authentication APIs

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/auth/register` | Create user | No / Admin depending on mode |
| POST | `/auth/login` | Login | No |
| POST | `/auth/refresh` | Refresh token | No |
| POST | `/auth/logout` | Logout | Yes |
| GET | `/auth/me` | Current user profile | Yes |

### Login Request

```json
{
  "email": "admin@example.com",
  "password": "Password123!"
}
```

### Login Response

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "id": "user_id",
      "name": "Admin User",
      "email": "admin@example.com",
      "role": "admin"
    },
    "accessToken": "jwt_access_token",
    "refreshToken": "jwt_refresh_token"
  }
}
```

---

## 11.2 Dashboard APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/dashboard/summary` | Main dashboard cards |
| GET | `/dashboard/agent-status` | Agents by status |
| GET | `/dashboard/alerts-severity` | Alerts by severity |
| GET | `/dashboard/alerts-timeline` | Timeline chart |
| GET | `/dashboard/top-rules` | Most triggered rules |
| GET | `/dashboard/top-attacked-agents` | Most attacked devices |
| GET | `/dashboard/risk-score` | Overall risk score |

### Dashboard Summary Response

```json
{
  "success": true,
  "data": {
    "agents": {
      "total": 25,
      "active": 21,
      "disconnected": 3,
      "pending": 1
    },
    "alerts": {
      "total": 140,
      "critical": 4,
      "high": 16,
      "medium": 43,
      "low": 77
    },
    "incidents": {
      "open": 5,
      "inProgress": 2,
      "closed": 18
    },
    "riskScore": 78
  }
}
```

---

## 11.3 Agents / Devices APIs

| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | `/agents` | List devices | viewer+ |
| GET | `/agents/:id` | Device details | viewer+ |
| POST | `/agents/sync` | Manual sync from Wazuh | admin / soc_analyst |
| GET | `/agents/:id/alerts` | Device alerts | viewer+ |
| GET | `/agents/:id/vulnerabilities` | Device vulnerabilities | viewer+ |
| GET | `/agents/:id/inventory` | Device inventory | viewer+ |
| GET | `/agents/:id/metrics` | Device metrics | viewer+ |
| PATCH | `/agents/:id/local-metadata` | Update local display metadata | admin |
| POST | `/agents/:id/restart` | Restart Wazuh agent | admin / soc_analyst |
| DELETE | `/agents/:id` | Delete Wazuh agent | admin |

### Agents Query Params

```text
?page=1
&limit=20
&status=active
&type=server
&criticality=high
&search=windows
```

### Agent Response

```json
{
  "success": true,
  "data": {
    "id": "mongo_agent_id",
    "wazuhAgentId": "001",
    "name": "Windows-Server-01",
    "ip": "192.168.1.10",
    "status": "active",
    "type": "server",
    "criticality": "high",
    "riskScore": 82,
    "os": {
      "name": "Windows Server",
      "version": "2022"
    },
    "position": {
      "x": 120,
      "y": 300,
      "z": 0
    },
    "lastAlertAt": "2026-06-29T10:30:00.000Z",
    "lastSyncedAt": "2026-06-29T10:31:00.000Z"
  }
}
```

---

## 11.4 Alerts APIs

| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | `/alerts` | List alerts | viewer+ |
| GET | `/alerts/:id` | Alert details | viewer+ |
| POST | `/alerts/sync` | Manual alerts sync | admin / soc_analyst |
| PATCH | `/alerts/:id/status` | Update alert status | soc_analyst+ |
| POST | `/alerts/:id/acknowledge` | Acknowledge alert | soc_analyst+ |
| POST | `/alerts/:id/create-incident` | Create incident from alert | soc_analyst+ |

### Alerts Query Params

```text
?page=1
&limit=20
&severity=high
&status=new
&agentId=001
&from=2026-06-01
&to=2026-06-29
&ruleId=5710
&search=brute
```

### Alert Response

```json
{
  "success": true,
  "data": {
    "id": "alert_mongo_id",
    "wazuhAlertId": "alert_unique_id",
    "timestamp": "2026-06-29T10:30:00.000Z",
    "severity": "high",
    "attackType": "brute_force",
    "status": "new",
    "agent": {
      "id": "001",
      "name": "Windows-Server-01",
      "ip": "192.168.1.10"
    },
    "rule": {
      "id": "5710",
      "level": 10,
      "description": "Possible brute force attack"
    },
    "source": {
      "ip": "10.0.0.5",
      "user": "admin"
    },
    "destination": {
      "ip": "192.168.1.10"
    },
    "mitre": ["T1110"]
  }
}
```

---

## 11.5 Incidents APIs

| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | `/incidents` | List incidents | viewer+ |
| POST | `/incidents` | Create incident | soc_analyst+ |
| GET | `/incidents/:id` | Incident details | viewer+ |
| PATCH | `/incidents/:id` | Update incident | soc_analyst+ |
| POST | `/incidents/:id/notes` | Add note | soc_analyst+ |
| POST | `/incidents/:id/assign` | Assign incident | soc_analyst+ |
| POST | `/incidents/:id/close` | Close incident | soc_analyst+ |

### Create Incident Request

```json
{
  "title": "Brute force attack on Windows Server",
  "description": "Multiple failed login attempts detected.",
  "severity": "high",
  "relatedAlertIds": ["alert_id_1"],
  "affectedAgentIds": ["agent_id_1"]
}
```

---

## 11.6 Digital Twin APIs

| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | `/twin/overview` | Twin summary | viewer+ |
| GET | `/twin/buildings` | Buildings list | viewer+ |
| POST | `/twin/buildings` | Create building | admin |
| GET | `/twin/buildings/:id` | Building details | viewer+ |
| POST | `/twin/rooms` | Create room | admin |
| PATCH | `/twin/rooms/:id` | Update room | admin |
| PATCH | `/twin/devices/:agentId/position` | Update virtual position | admin |
| GET | `/twin/graph` | Nodes and edges for visualization | viewer+ |

### Twin Graph Response

```json
{
  "success": true,
  "data": {
    "nodes": [
      {
        "id": "agent-001",
        "agentId": "001",
        "label": "Windows-Server-01",
        "type": "server",
        "status": "active",
        "riskLevel": "high",
        "position": {
          "x": 120,
          "y": 300,
          "z": 0
        },
        "roomId": "server-room",
        "buildingId": "main-building"
      }
    ],
    "edges": [
      {
        "source": "router-01",
        "target": "agent-001",
        "type": "network"
      }
    ]
  }
}
```

---

## 11.7 Reports APIs

| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | `/reports/security-summary` | Security summary | viewer+ |
| GET | `/reports/asset-inventory` | Assets report | viewer+ |
| GET | `/reports/incidents` | Incidents report | viewer+ |
| POST | `/reports/generate-pdf` | Generate PDF report | soc_analyst+ |
| GET | `/reports/:id/download` | Download report | viewer+ |

---

## 11.8 Sync / System APIs

| Method | Endpoint | Description | Role |
|---|---|---|---|
| GET | `/sync/jobs` | Sync job status | admin |
| POST | `/sync/run/agents` | Manual agents sync | admin |
| POST | `/sync/run/alerts` | Manual alerts sync | admin |
| POST | `/sync/run/vulnerabilities` | Manual vulnerabilities sync | admin |
| GET | `/system/health` | Backend health | public/internal |
| GET | `/system/wazuh-health` | Wazuh connection health | admin |


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 12. Socket.IO Realtime Contract

## Connection

Flutter connects after login using the JWT token.

```text
socket.io connection auth:
{
  token: "jwt_access_token"
}
```

## Events Sent From Backend to Flutter

| Event | Description |
|---|---|
| `agents.updated` | Agents list/status changed |
| `agent.status.changed` | Specific agent status changed |
| `alert.created` | New alert stored |
| `alert.updated` | Alert status changed |
| `incident.created` | New incident created |
| `incident.updated` | Incident status changed |
| `dashboard.updated` | Dashboard summary changed |
| `sync.completed` | Sync job completed |
| `sync.failed` | Sync job failed |

### `alert.created` Payload

```json
{
  "event": "alert.created",
  "data": {
    "id": "alert_mongo_id",
    "severity": "high",
    "attackType": "brute_force",
    "agent": {
      "id": "001",
      "name": "Windows-Server-01"
    },
    "timestamp": "2026-06-29T10:30:00.000Z"
  }
}
```

### `agent.status.changed` Payload

```json
{
  "event": "agent.status.changed",
  "data": {
    "wazuhAgentId": "001",
    "name": "Windows-Server-01",
    "oldStatus": "active",
    "newStatus": "disconnected",
    "changedAt": "2026-06-29T10:30:00.000Z"
  }
}
```


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 13. Wazuh Integration Plan

## 13.1 Wazuh Server API

Used for:

- Agents list.
- Agent details.
- Agent status summary.
- Agent restart.
- Agent deletion.
- Manager health.
- Rules and manager data if needed.

### Example Internal Calls

```http
GET /agents
GET /agents/{agent_id}
GET /agents/summary/status
PUT /agents/{agent_id}/restart
DELETE /agents?agents_list=001&status=all&older_than=0s
```

## 13.2 Wazuh Indexer API

Used for:

- Alerts search.
- Alert analytics.
- Vulnerability data.
- Inventory data.
- Monitoring data.

### Main Index Patterns

```text
wazuh-alerts-*
wazuh-monitoring-*
wazuh-statistics-*
wazuh-states-vulnerabilities-*
wazuh-states-inventory-system-*
wazuh-states-inventory-hardware-*
wazuh-states-inventory-networks-*
wazuh-states-inventory-processes-*
wazuh-states-inventory-packages-*
wazuh-states-inventory-ports-*
```

## 13.3 Sync Strategy

| Data Type | Source | Recommended Interval |
|---|---|---|
| Agents | Wazuh Server API | 60 seconds |
| Alerts | Wazuh Indexer API | 10–30 seconds |
| Vulnerabilities | Wazuh Indexer API | 10–15 minutes |
| Inventory | Wazuh Indexer API | 10–15 minutes |
| Manager stats | Wazuh Server/Indexer | 1–5 minutes |

## 13.4 Normalization Rules

Backend should never send raw Wazuh responses directly to Flutter.

Backend should normalize:

- agent ID
- agent name
- IP
- OS
- status
- severity
- rule ID
- rule level
- attack type
- MITRE ID
- source IP
- destination IP
- timestamp

Raw Wazuh data may be stored in MongoDB under:

```js
rawWazuh: {}
```

But frontend should consume only normalized fields.


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 14. Action Handling Rules

Actions must be handled safely.

## Supported Actions

```text
restart_agent
delete_agent
acknowledge_alert
create_incident
close_incident
assign_incident
```

## Required Flow

```text
1. Receive frontend request
2. Validate JWT
3. Validate role
4. Create action_request in MongoDB with status=pending
5. Execute Wazuh/API/internal action
6. Store raw response or error
7. Mark action as success/failed/partial
8. Create audit log
9. Return clean response to Flutter
```

## Important Rule

Never update MongoDB as if the Wazuh action succeeded before receiving the Wazuh response.

MongoDB should record action intent first, then final result after execution.


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 15. Frontend Handoff Package

Backend must deliver the following to frontend.

## 15.1 API Base Details

```text
Base URL:
http://localhost:5000/api/v1

Auth:
Bearer Token

Realtime:
Socket.IO with JWT auth
```

## 15.2 Test Users

```json
[
  {
    "role": "admin",
    "email": "admin@example.com",
    "password": "Password123!"
  },
  {
    "role": "soc_analyst",
    "email": "analyst@example.com",
    "password": "Password123!"
  },
  {
    "role": "viewer",
    "email": "viewer@example.com",
    "password": "Password123!"
  }
]
```

## 15.3 Frontend Receives

- API documentation.
- Postman collection.
- Auth flow.
- Headers format.
- Query params format.
- Sample request bodies.
- Sample responses.
- Error response standard.
- Socket.IO event list.
- Pagination standard.
- Test credentials.
- Mock mode data if Wazuh is temporarily unavailable.

## 15.4 Required Headers

```http
Authorization: Bearer <ACCESS_TOKEN>
Content-Type: application/json
```

## 15.5 Pagination Standard

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "pages": 5,
    "hasNext": true,
    "hasPrev": false
  }
}
```

## 15.6 Filters Standard

Use query params:

```text
?page=1
&limit=20
&search=
&status=
&severity=
&type=
&from=
&to=
```

## 15.7 Frontend Integration Order

Recommended frontend integration order:

```text
1. Auth APIs
2. Dashboard summary APIs
3. Agents list
4. Agent details
5. Alerts list
6. Alert details
7. Digital Twin graph
8. Incidents
9. Reports
10. Socket.IO realtime events
```


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 16. What Backend Receives From Other Tracks

## 16.1 From Frontend Track

Backend should receive:

- List of screens.
- Required fields for each screen.
- UI filters required for each page.
- Digital Twin visualization format.
- Required status colors.
- Required alert severity colors.
- Expected pagination behavior.
- Expected search behavior.
- Required realtime updates.
- Preferred API response shape if already designed.

## 16.2 From SOC / Wazuh Track

Backend should receive:

- Wazuh Manager URL.
- Wazuh API credentials or service account.
- Wazuh Indexer URL.
- Wazuh Indexer credentials.
- TLS/certificate handling details.
- Agent list.
- Agent groups.
- Sample generated alerts.
- Detection rules used in demo.
- Attack simulation plan.
- Expected demo timeline.
- Any custom rules or custom fields.

## 16.3 From Cloud / Deployment Track

Backend should receive:

- MongoDB connection string.
- Server URL.
- Deployment environment.
- HTTPS details.
- Firewall rules.
- Wazuh network reachability details.
- Logging path.
- Backup plan.
- Restart/deployment command.


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 17. Postman Testing Plan

## Collections Required

```text
01_Auth
02_Dashboard
03_Agents
04_Alerts
05_Incidents
06_Digital_Twin
07_Actions
08_Reports
09_System_Health
```

## Postman Environments

```text
local
staging
production
```

## Required Variables

```text
base_url
access_token
refresh_token
agent_id
alert_id
incident_id
report_id
```

## Minimum Test Flow

```text
1. Login as admin
2. Check backend health
3. Check Wazuh health
4. Run agents sync
5. Get agents list
6. Get agent details
7. Run alerts sync
8. Get alerts list
9. Get alert details
10. Create incident from alert
11. Add incident note
12. Close incident
13. Generate report
14. Download report
```


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 18. Error Response Standard

All backend errors should follow one shape.

```json
{
  "success": false,
  "message": "Human readable error message",
  "code": "ERROR_CODE",
  "details": {}
}
```

## Common Error Codes

```text
VALIDATION_ERROR
UNAUTHORIZED
FORBIDDEN
NOT_FOUND
WAZUH_AUTH_FAILED
WAZUH_CONNECTION_FAILED
WAZUH_REQUEST_FAILED
SYNC_FAILED
ACTION_FAILED
INTERNAL_SERVER_ERROR
```

## Example

```json
{
  "success": false,
  "message": "Wazuh connection failed",
  "code": "WAZUH_CONNECTION_FAILED",
  "details": {
    "service": "wazuh-server-api"
  }
}
```


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 19. Security Standards

## Backend Security

- JWT authentication.
- Role-based access control.
- Password hashing.
- Request validation.
- Rate limiting.
- CORS restrictions.
- Helmet security headers.
- Audit logs for sensitive actions.
- No Wazuh credentials exposed to frontend.
- No raw stack traces in production responses.
- No real secrets committed to GitHub.

## Wazuh Security

- Change default Wazuh credentials.
- Use service account with minimum required permissions.
- Restrict network access to Wazuh APIs.
- Use HTTPS.
- Handle certificates correctly.
- Do not expose Wazuh Manager or Indexer publicly unless secured properly.

## MongoDB Security

- Use authenticated MongoDB.
- Use MongoDB Atlas IP allowlist or private network where possible.
- Do not expose database publicly.
- Backup database.
- Avoid storing unnecessary sensitive raw logs.
- Redact sensitive fields in logs.


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 20. Demo Scenario

This is the recommended graduation project demo flow.

```text
1. User logs into Flutter dashboard.
2. Dashboard shows agents and risk summary.
3. Backend syncs agents from Wazuh.
4. Devices appear in the Digital Twin visualization.
5. SOC track simulates a brute force attack.
6. Wazuh detects the attack.
7. Backend syncs the new alert from Wazuh Indexer.
8. Alert is stored in MongoDB.
9. Socket.IO sends alert.created to Flutter.
10. Flutter highlights the attacked device.
11. Analyst opens alert details.
12. Analyst creates an incident from the alert.
13. Analyst adds investigation notes.
14. Analyst executes an allowed action if needed.
15. Backend logs the action.
16. Analyst generates a security report.
```


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 21. Final Delivery Checklist

## Backend Checklist

- [ ] Express server running.
- [ ] MongoDB connected.
- [ ] Auth APIs done.
- [ ] RBAC middleware done.
- [ ] Wazuh Server API client done.
- [ ] Wazuh Indexer API client done.
- [ ] Agents sync done.
- [ ] Alerts sync done.
- [ ] Dashboard APIs done.
- [ ] Digital Twin APIs done.
- [ ] Incidents APIs done.
- [ ] Action request flow done.
- [ ] Audit logs done.
- [ ] Reports APIs done.
- [ ] Socket.IO events done.
- [ ] Error response standard applied.
- [ ] Postman collection prepared.
- [ ] `.env.example` prepared.
- [ ] README prepared.
- [ ] Frontend handoff prepared.

## Frontend Checklist

- [ ] Login integrated.
- [ ] Token storage implemented.
- [ ] Dashboard integrated.
- [ ] Agents page integrated.
- [ ] Agent details page integrated.
- [ ] Alerts page integrated.
- [ ] Alert details page integrated.
- [ ] Digital Twin graph integrated.
- [ ] Incidents integrated.
- [ ] Reports integrated.
- [ ] Socket.IO connected.
- [ ] Loading states handled.
- [ ] Error states handled.
- [ ] Empty states handled.

## SOC / Wazuh Checklist

- [ ] Wazuh Manager running.
- [ ] Wazuh Indexer running.
- [ ] Wazuh Dashboard running.
- [ ] Agents installed.
- [ ] Agents visible in Wazuh.
- [ ] API credentials provided to backend.
- [ ] Indexer credentials provided to backend.
- [ ] Attack simulation prepared.
- [ ] Sample alerts generated.
- [ ] Detection rules documented.

## Cloud / Deployment Checklist

- [ ] Backend deployed.
- [ ] MongoDB deployed or connected.
- [ ] Environment variables configured.
- [ ] HTTPS configured.
- [ ] Firewall configured.
- [ ] Wazuh reachable from backend.
- [ ] Logs available.
- [ ] Backup plan ready.
- [ ] Demo URL ready.


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# 22. References

- Wazuh Server API documentation: https://documentation.wazuh.com/current/user-manual/api/index.html
- Wazuh Server API authentication: https://documentation.wazuh.com/current/user-manual/api/getting-started.html
- Wazuh API request/response format: https://documentation.wazuh.com/current/user-manual/api/requests-responses.html
- Wazuh API reference: https://documentation.wazuh.com/current/user-manual/api/reference.html
- Wazuh Indexer API documentation: https://documentation.wazuh.com/current/user-manual/indexer-api/index.html
- Wazuh Indexer indices: https://documentation.wazuh.com/current/user-manual/wazuh-indexer/wazuh-indexer-indices.html
- Remove agents using Wazuh Server API: https://documentation.wazuh.com/current/user-manual/agent/agent-management/remove-agents/restful-api-remove.html


<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>

---

# Final Backend Position

The backend should be implemented as:

```text
Secure Bridge API
+ Wazuh Integration Layer
+ MongoDB Read Model
+ Digital Twin Metadata Store
+ Frontend API Gateway
+ Realtime Event Gateway
+ Action Audit Layer
```

This makes the project clean, scalable, demo-ready, and easy for all tracks to integrate around one stable backend contract.

<p align="right"><a href="#interactive-table-of-contents">⬆ Return to Top</a></p>
