# Comprehensive Project Report Notes: ICEntral

> This document is prepared as a ready-to-use source for writing your final **Lab/Project Report** in the required format.

---

## Cover Page (Template You Can Copy)

Use the following block on your report cover page and fill in your personal/team details:

- **Project Title:** ICEntral – Multi-Service Academic Community Platform
- **Name:** [Your Full Name]
- **ID:** [Your Student ID]
- **Group No.:** [Group Number]
- **Team Name:** [Team Name]
- **Course Code:** [Course Code]
- **Course Title:** [Course Title]
- **Current Semester:** [e.g., Spring 2026]
- **Current Session:** [e.g., 2025–2026]

Optional additions:
- Department name
- University name
- Submission date
- Instructor name

---

## 1. Introduction

ICEntral is a department-centric academic community platform designed to unify communication, opportunity sharing, collaboration, and moderation activities for university users. The system combines multiple features in one web application: announcements, academic events, achievements, job posts, alumni verification, direct messaging, notifications, collaboration posts, and moderator-managed newsletters.

Unlike a single monolithic backend, ICEntral follows a **microservice-oriented architecture**. A React frontend communicates with an API gateway, which routes requests to specialized backend services (auth, user, post, job, and chat). This separation improves maintainability and allows service-level scaling.

### Problem Addressed

Departments often rely on fragmented channels (social media groups, email threads, messaging apps) for announcements, events, and opportunities. This causes:
- information loss,
- delayed communication,
- weak moderation control,
- poor discoverability of opportunities,
- and lack of structured alumni engagement.

ICEntral addresses these issues through a centralized, role-aware platform.

### Primary Objectives

- Provide one unified platform for academic social/administrative interactions.
- Support role-based capabilities (student, alumni, faculty/admin moderators).
- Enable structured post types (announcements, jobs, events, collaboration).
- Add collaboration, messaging, and notifications to improve engagement.
- Include moderation workflows (alumni verification and newsletter management).

---

## 2. Background Research

### Conceptual Foundation

The project reflects common patterns in modern web systems:

1. **Microservices pattern**
   - Independent backend services by domain responsibility.
   - Better modularity and deployment flexibility.

2. **API Gateway pattern**
   - Single entry point for frontend clients.
   - Simplifies frontend integration and centralizes proxy/routing.

3. **Role-Based Access Control (RBAC)**
   - User permissions differ by role (student, alumni, faculty/admin).
   - Protects moderation and privileged operations.

4. **Real-time messaging architecture**
   - Uses Socket.IO and JWT-authenticated sockets for direct chat.

5. **Hybrid data access strategy**
   - Supabase client for standard CRUD.
   - Direct PostgreSQL queries in services requiring advanced query workloads (e.g., search/chat).

### Comparable System Types

This platform concept aligns with systems like:
- university social intranets,
- campus opportunity portals,
- moderated alumni engagement platforms,
- integrated student communication dashboards.

ICEntral’s distinction is combining these in one stack with moderator workflows and newsletter tooling.

---

## 3. Proposed Methodology

### Development Method (Suggested for Report)

You can present the methodology as **iterative/incremental agile development**:

1. Requirement analysis (roles, post flows, messaging, moderation).
2. Service decomposition (auth/user/post/job/chat).
3. Database schema definition by service.
4. API design and gateway routing.
5. Frontend route/page integration.
6. Feature validation and health checks.
7. Deployment and containerization via Docker Compose.

### System Architecture Methodology

- **Frontend:** React + Vite SPA for user interaction.
- **Gateway:** Express proxy routing based on URL namespaces.
- **Services:** Domain-isolated Express services.
- **Data layer:** Supabase tables + direct Postgres where required.
- **Security:** JWT authentication for protected endpoints and sockets.
- **Operations:** Dockerized services with environment-based configuration.

### High-Level Request Flow

1. User interacts with frontend at `http://localhost:5173`.
2. Frontend calls gateway at `http://localhost:5000`.
3. Gateway forwards to target service:
   - `/auth` -> auth-service,
   - `/users` -> user-service,
   - `/posts` -> post-service,
   - `/jobs` -> job-service,
   - `/chat` -> chat-service.
4. Service validates token/inputs, performs DB operation, returns response.
5. Frontend updates UI (and receives real-time updates for chat via Socket.IO).

---

## 4. Required Tools

### Core Technologies

- **Frontend:** React, React Router, Vite
- **Backend:** Node.js, Express
- **Gateway Proxy:** `http-proxy-middleware`
- **Database/Backend-as-a-Service:** Supabase
- **Direct DB Access:** PostgreSQL driver/pool usage (where needed)
- **Authentication:** JWT (`jsonwebtoken`)
- **Realtime:** Socket.IO
- **Email:** Nodemailer (newsletter delivery)
- **Containerization:** Docker, Docker Compose

### Development Utilities

- npm for package management
- dotenv for environment variables
- CORS middleware
- multer for avatar upload handling (user-service)

### Infrastructure Requirements

- Supabase project credentials (`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`)
- DB connection string (`SUPABASE_DB_URL`) for services using direct SQL
- SMTP credentials for real newsletter sending

---

## 5. Implementation

## 5.1 Repository Structure

- `frontend/` – React client
- `api-gateway/` – central Express reverse proxy
- `services/auth-service/` – authentication endpoints
- `services/user-service/` – profile & alumni verification operations
- `services/post-service/` – feed/posts/events/collab/newsletter/search
- `services/job-service/` – job application lifecycle + notifications
- `services/chat-service/` – direct messaging APIs + Socket.IO
- `docker-compose.yml` – full multi-service local stack

## 5.2 Service Responsibilities

### API Gateway
- Proxies domain routes to internal services.
- Provides a consolidated `/health` endpoint checking all dependencies.
- Supports websocket upgrade forwarding for chat.

### Auth Service
- Handles signup/login-style authentication flow.
- Issues/verifies JWT-compatible access pathways across services.
- Provides health endpoints.

### User Service
- Manages profile data and visibility settings.
- Supports avatar upload and URL validation.
- Handles alumni verification applications.
- Tracks notification read state/user preferences.

### Post Service
- Core post/feed operations and post-type handling.
- Search support with paging/cursor mechanics.
- Event support (including volunteer enrollment).
- Collaboration module (requests, memberships, notifications).
- Newsletter composition/scheduling/sending infrastructure.

### Job Service
- Accepts job applications tied to job posts.
- Stores applicant documents/metadata.
- Provides job-owner notification endpoints.

### Chat Service
- Conversation creation/listing and message APIs.
- JWT-authenticated socket connections.
- Room-based join/leave for conversation streams.

## 5.3 Frontend Feature Map

Major navigable pages include:
- Authentication (`/login`, `/signup`)
- Home feed (`/home`)
- Search (`/search`)
- Post detail (`/posts/:postId`)
- Job portal + application + application inbox
- Alumni verification
- Notifications
- Direct chat
- Dashboard
- Public profile pages
- Collaboration list/detail
- Events page
- Moderator pages (moderation + newsletter) with route guard

## 5.4 Data & Schema Setup

Before running, SQL schemas should be executed in Supabase (as documented):
1. base `public.users` alignment,
2. `services/user-service/schema.sql`,
3. `services/post-service/schema.sql`,
4. `services/job-service/schema.sql`,
5. `services/chat-service/schema.sql`.

## 5.5 Deployment/Execution

### Dockerized startup
```bash
docker compose up --build
```

### Default local endpoints
- Frontend: `http://localhost:5173`
- Gateway: `http://localhost:5000`
- Health check: `http://localhost:5000/health`

---

## 6. Result and Discussion

### Observed Outcomes from Codebase Analysis

1. **Successful modularization**
   - Clear domain boundaries across backend services.

2. **Unified entry point for clients**
   - Gateway design avoids frontend coupling with internal service addresses.

3. **Feature breadth**
   - Beyond feed/posts, system includes jobs, alumni verification, collab tools, realtime chat, notifications, and newsletters.

4. **Operational readiness**
   - Containerized setup, health endpoints, environment-driven configuration.

5. **Production-oriented concerns addressed**
   - Input normalization/validation in services,
   - role checks and protected routes,
   - CORS handling,
   - graceful shutdown logic in chat service.

### Discussion: Strengths

- Scalable architecture compared with monolith.
- Easier team parallel development by service ownership.
- Good extension points for future modules.
- Strong alignment with academic use cases.

### Discussion: Limitations / Risks

- Multiple services increase operational complexity (observability, distributed debugging).
- Requires careful schema coordination across services.
- Secrets/config management must be disciplined.
- Chat and search rely on direct DB configuration quality.
- End-to-end testing setup is not yet strongly documented in repository root.

---

## 7. Conclusion

ICEntral demonstrates a robust multi-service academic platform architecture that centralizes communication and opportunity management for university communities. The project achieves integration of content sharing, moderation, collaboration, job workflows, and realtime messaging in one unified user experience.

From a software engineering perspective, the repository shows practical implementation of gateway-based microservices, role-aware access control, and containerized development workflows. Overall, it is a strong foundation for both academic demonstration and further production hardening.

---

## 8. Future Work

Recommended future enhancements to mention in your report:

1. **Testing & Quality**
   - Add automated unit/integration/e2e test suites and CI pipelines.

2. **Observability**
   - Centralized logging, metrics dashboards, and distributed tracing.

3. **Security hardening**
   - Refresh-token strategy, rate limiting, stricter security headers, audit logs.

4. **Performance optimization**
   - Caching layer, pagination strategy tuning, DB index refinement.

5. **Notification expansion**
   - Push notifications and email digests beyond newsletters.

6. **Advanced moderation**
   - Content reporting queues, abuse detection heuristics.

7. **UX improvements**
   - Better accessibility, mobile responsiveness, and analytics-driven UI refinements.

8. **Deployment maturity**
   - Kubernetes or managed cloud deployment with secret vault integration.

---

## 9. Reference

Use this section in your final report. Suggested references based on the stack:

1. React Documentation — https://react.dev/
2. Vite Documentation — https://vite.dev/
3. Node.js Documentation — https://nodejs.org/
4. Express Documentation — https://expressjs.com/
5. Supabase Documentation — https://supabase.com/docs
6. Socket.IO Documentation — https://socket.io/docs/
7. JSON Web Token (JWT) Introduction — https://jwt.io/introduction
8. Docker Documentation — https://docs.docker.com/
9. Docker Compose Documentation — https://docs.docker.com/compose/
10. REST API design references (any course-approved source)

### Project-Specific References (Primary)

- Repository `README.md`
- `docker-compose.yml`
- `api-gateway/index.js`
- `frontend/src/App.jsx`
- `services/auth-service/index.js`
- `services/user-service/index.js`
- `services/post-service/index.js`
- `services/job-service/index.js`
- `services/chat-service/index.js`

---

## Appendix (Optional to Include in Final Submission)

### A. Suggested Report Writing Strategy

- Convert each section in this file into formal report prose.
- Add diagrams:
  - Architecture diagram,
  - ER diagram (per service or shared schema),
  - Sequence diagram (login/post/chat flow).
- Add screenshots from running app pages.
- Include team contribution breakdown.

### B. Suggested Screenshots

- Login/Signup
- Home feed
- Job post and application flow
- Alumni verification page
- Chat page
- Moderation/newsletter panel
- System health endpoint output

