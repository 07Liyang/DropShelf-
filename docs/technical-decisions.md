# DropShelf MVP Technical Decisions

Status: approved for MVP implementation

This document defines the technical boundaries for the DropShelf MVP. The
decisions are intentionally sized for a Full Stack Open learning project and
software-engineering portfolio. They should demonstrate sound full-stack
engineering without introducing production-SaaS complexity prematurely.

## 1. Application Architecture

DropShelf uses a browser-based client, a REST API, a real-time notification
channel, PostgreSQL, and object storage.

- Frontend: React, TypeScript, and Vite
- Backend: Node.js 24 LTS, Express, and TypeScript
- Database: PostgreSQL 17
- ORM: Prisma
- Real-time communication: Socket.IO
- Server-state management: TanStack Query
- Runtime validation: Zod
- Package manager: npm workspaces with `frontend` and `backend`

The frontend and backend live in the same repository but remain separately
deployable applications.

The repository uses one root `package-lock.json`. Root scripts provide the
common `lint`, `typecheck`, `test`, and `build` commands used locally and in CI.

## 2. Repository Structure

The repository will use the following top-level structure:

```text
DropShelf-/
├── frontend/
├── backend/
├── docs/
├── .github/
│   └── workflows/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── AGENTS.md
└── README.md
```

The existing repository root is used directly. A nested `dropshelf/` directory
must not be created.

## 3. Frontend

- React Router manages client-side routes.
- TanStack Query manages REST-backed server state.
- Socket.IO notifications invalidate or update relevant cached state.
- The initial prototype uses no UI component library.
- The UI must support mobile and desktop browsers.
- User-generated text is rendered as text, never as untrusted HTML.

The first frontend prototype may use static data. API integration, tokens,
Socket.IO, QR-code dependencies, and file uploads belong to later phases.

## 4. Backend and API

- Express exposes REST endpoints under `/api`.
- `app.ts` configures the application; `server.ts` starts the HTTP server.
- `GET /api/health` provides a health check.
- REST APIs perform all persistent state changes.
- Socket.IO publishes notifications only after successful database operations.
- Initial loading and reconnect recovery use REST, not Socket.IO event history.
- Zod validates request parameters, bodies, environment variables, and relevant
  response boundaries.

## 5. Data Model

The core entities are:

- `Room`: UUID v4 ID, name, access code, creation time, and expiration time
- `RoomAccessToken`: token hash, room ID, creation time, and expiration time
- `Item`: UUID v4 ID, room ID, type, content or file reference, and creation time
- `FileMetadata`: item ID, original filename, storage key, MIME type, and size

Supported item types are text, link, image, and file.

Initial input and capacity limits are:

- Room name: 1 to 80 characters
- Text item: 1 to 10,000 characters
- Link item: at most 2,048 characters and only `http:` or `https:`
- Original filename: at most 255 characters
- Items per room: at most 500

Items are returned as a complete snapshot in the MVP and ordered by
`createdAt ASC, id ASC`. Pagination is deferred until a later version.

Room expiration is calculated from server-side creation time. Activity does not
extend the lifetime. Supported lifetimes are 1 hour, 24 hours, and 7 days.

## 6. Room Identification and Joining

The MVP uses exactly three room-access concepts:

| Concept | Responsibility |
|---|---|
| Room ID | Public, high-entropy identifier used to locate a room and build its share URL |
| Access Code | Six-character code used as the manual join alternative |
| Room Access Token | Anonymous room-scoped session credential used after creation or joining |

There is no separate URL join secret in the MVP.

Although the Room ID is the database primary identifier, it is also exposed in
the share URL. It must therefore be high entropy and impractical to guess.
Room IDs use UUID v4 generated with Node.js `crypto.randomUUID()`.

The share URL has the form:

```text
/rooms/:roomId
```

The QR code contains the same share URL.

The access code excludes visually ambiguous characters `0`, `O`, `1`, and `I`.
It is normalized to uppercase, stored in the `Room` table, protected by a unique
index, and removed when the room is cleaned up. Code generation retries on a
collision.

The access code is a short-lived sharing code rather than a password. Storing it
allows authorized room participants to retrieve and share it after refresh.
Join attempts are rate-limited:

- Access-code join: 10 failed attempts per IP per 15 minutes
- Room-ID join: 60 attempts per IP per 15 minutes
- General API limit: 300 requests per IP per 15 minutes

The MVP may use an in-memory rate limiter because production runs a single
backend instance. Distributed rate limiting is deferred.

## 7. Anonymous Room Authorization

The MVP has no user accounts, login, roles, or membership model.

Creating a room immediately returns a Room Access Token. Joining by Room ID or
access code validates that the room exists and has not expired, then returns a
new Room Access Token.

Recommended flows:

```text
POST /api/rooms
  -> create room
  -> return room, access code, and Room Access Token

POST /api/rooms/:roomId/join
  -> validate room
  -> return room and Room Access Token

POST /api/rooms/join
  -> validate access code
  -> return room and Room Access Token
```

Joining is a state-changing token-issuance operation and therefore uses `POST`.
A normal page `GET` must not issue a token.

The token is an opaque 256-bit value generated with
`crypto.randomBytes(32)` and encoded as Base64URL. The server stores only its
SHA-256 hash under a unique index. It is scoped to one room and its `expiresAt`
equals the room's `expiresAt`. The raw token is returned only after successful
creation or joining.

The client stores the token in `sessionStorage` under
`dropshelf:room-token:<roomId>` so that refresh works while the credential is
removed when the browser session ends. This is an explicit MVP trade-off: the
application must prevent XSS because JavaScript can access web storage.

A valid token is required for:

- Reading room metadata and items
- Creating and deleting items
- Joining the Socket.IO room
- Uploading and downloading files

The server derives room authorization from the validated token. It must never
trust a client-supplied Room ID without verifying that it matches the token's
room. An expired room invalidates all of its tokens.

This is an anonymous room session, not user authentication.

Protected REST resources use these paths:

```text
POST   /api/rooms
POST   /api/rooms/join
POST   /api/rooms/:roomId/join
GET    /api/rooms/:roomId
GET    /api/rooms/:roomId/items
POST   /api/rooms/:roomId/items
DELETE /api/rooms/:roomId/items/:itemId
POST   /api/rooms/:roomId/files
GET    /api/rooms/:roomId/files/:fileId/download
```

## 8. Real-Time Communication

- Socket.IO authenticates connections with the Room Access Token.
- A client may subscribe only to the room authorized by its token.
- Events are emitted only after the corresponding REST operation succeeds.
- Required MVP events include item creation and item deletion.
- Clients recover from reconnects by fetching current state through REST.
- Production connections use WSS.

### Durable History and Offline Catch-Up

Room items are durable application state. Every successfully created item
is stored in PostgreSQL before any Socket.IO notification is emitted.

Socket.IO is not the source of truth and does not retain room history.
Its responsibility is to notify currently connected clients about
committed changes.

When a client first enters or reconnects to a room, it must:

1. Authenticate and establish its room subscription.
2. Fetch the current room items through REST.
3. Merge the REST snapshot and any concurrent Socket.IO events by stable
   item ID.
4. Sort the merged list by `createdAt ASC, id ASC`.
5. Continue processing real-time events.

This ordering prevents an item from being missed if it is created while
the client is transitioning from the initial REST request to the
real-time subscription.

Items remain available only until they are explicitly deleted or the
room expires.

### Bidirectional Room Participation

All valid Room Access Tokens have the same room-level capabilities in
the MVP. Any participating device may create supported item types and
receive changes made by other devices. Any participant with a valid token may
also delete any item in that room.

The MVP does not distinguish between room owner, sender, receiver, or
collaborator roles. Role-based permissions and item ownership rules are
post-MVP features.

## 9. File Upload, Storage, and Download

Initial MVP limits are:

- Maximum file size: 10 MB
- Maximum total file storage per room: 100 MB
- Allowed types: JPEG, PNG, WebP, PDF, plain text, and ZIP

JPEG, PNG, and WebP support inline image preview. PDF supports authenticated
preview. Plain text is previewed only as escaped text. ZIP displays metadata and
supports download without inline preview. HTML, JavaScript, SVG, executable
files, and all unlisted types are rejected.

File extension, declared MIME type, and server-side content validation must be
handled consistently. The server never trusts the browser-declared MIME type by
itself.

PostgreSQL stores metadata only. Binary data is not stored in PostgreSQL.

Local development may use disk storage behind a storage interface. Production
uses a private S3-compatible object store, with Cloudflare R2 as the provisional
provider. Production files must not rely on a container filesystem.

Storage keys are server-generated random identifiers. Original filenames are
stored only as metadata and are never used directly as object paths.

For the MVP, downloads go through an authenticated backend endpoint:

```text
Room Access Token -> backend authorization -> private object storage -> response
```

Short-lived signed download URLs are deferred to a later version. Authenticated
preview requests may create temporary browser Object URLs. Download responses
use safe content disposition and disable MIME sniffing.

## 10. Expiration and Cleanup

- Server time is authoritative.
- Every protected operation checks room expiration.
- Expired rooms cannot be read, modified, subscribed to, uploaded to, or
  downloaded from.
- A background cleanup job removes expired rooms, items, file metadata, access
  tokens, and stored objects.
- Cleanup is idempotent and retryable.
- Temporary object-storage failures must not cause unrelated data deletion.
- Cleanup failures must be logged without logging raw access tokens.

The backend runs cleanup once at startup and every 15 minutes afterward. Request
authorization rejects an expired room immediately and does not wait for cleanup.

For each expired room, cleanup first attempts to delete associated storage
objects and then deletes the Room record, allowing database cascades to remove
tokens, items, and file metadata. A missing storage object counts as success. A
failed room remains expired and is retried in the next run. The MVP uses one
backend instance and does not require a separate worker or message queue.

## 11. Docker and Local Development

Local PostgreSQL 17 runs through Docker Compose using `postgres:17-alpine`.

- Docker Compose starts PostgreSQL only.
- A named volume preserves local database data.
- PostgreSQL has a health check.
- Configuration comes from environment variables.
- Production credentials are never committed.

The backend receives a production Dockerfile before P5 release-quality work.
The frontend does not need to be containerized because it is deployed as a
static frontend application.

The initial repository setup must verify that PostgreSQL starts and becomes
healthy. If Docker is unavailable, initialization reports the failed check
instead of claiming successful verification.

Initial environment variables are:

```text
# Backend
NODE_ENV
PORT
DATABASE_URL
CLIENT_ORIGIN

# Frontend
VITE_API_BASE_URL
VITE_SOCKET_URL

# Docker Compose
POSTGRES_DB
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_PORT
```

File storage adds the following variables in P3:

```text
STORAGE_DRIVER
LOCAL_UPLOAD_DIR
S3_ENDPOINT
S3_REGION
S3_BUCKET
S3_ACCESS_KEY_ID
S3_SECRET_ACCESS_KEY
```

Frontend `VITE_*` variables are public configuration and must never contain
secrets.

## 12. CI and Deployment

GitHub Actions provides continuous integration from repository initialization.

Initial CI runs:

- Dependency installation
- Linting
- Type checking
- Unit tests
- Frontend production build
- Backend production build

CI uses Node.js 24, installs the root lock file with `npm ci`, and invokes the
root `lint`, `typecheck`, `test`, and `build` scripts. GitHub Actions runs on
pull requests and pushes to the main branch. Initial CI deploys nothing.

API integration tests and a PostgreSQL service are added when database-backed
APIs exist.

Continuous deployment is not part of initial repository setup. It may be added
later after deployment targets are confirmed.

Before release, deployment validation covers:

- Database migrations
- Backend image build and startup
- Backend health check
- Frontend and backend deployments
- HTTPS and WSS connectivity
- PostgreSQL connectivity
- Object-storage connectivity
- Executable rollback steps

Provisional providers are Vercel for the frontend, Render or Railway for the
backend, Neon for PostgreSQL, and Cloudflare R2 for object storage. Final cloud
provider selection is deferred until before P5 deployment work.

## 13. Security and Encryption Boundaries

- Production HTTP uses HTTPS and Socket.IO uses WSS.
- Encryption at rest relies on the selected managed PostgreSQL and object-storage
  providers.
- Application-level end-to-end encryption is out of scope.
- Room join endpoints, especially access-code joining, are rate-limited.
- Every protected REST request, Socket.IO join, upload, and download validates
  the Room Access Token and room expiration.
- User text and filenames are escaped before rendering.
- Untrusted HTML is never rendered.
- Object storage remains private.
- Security headers, restrictive CORS, and `X-Content-Type-Options: nosniff` are
  configured before release.
- Responses containing tokens use `Cache-Control: no-store`.
- Raw access codes and Room Access Tokens are not written to logs.
- Secrets and production configuration are supplied through environment
  variables.

The MVP does not include end-to-end encryption, device binding, CAPTCHA,
advanced intrusion detection, user-level permissions, or audit logs.

## 14. Testing and Quality Gates

The testing stack is:

- Vitest for unit tests
- React Testing Library for frontend component tests
- Supertest for API integration tests
- Playwright for critical end-to-end and multi-browser flows

The browser target is the latest two major versions of Chrome, Edge, and
Firefox, plus current Safari, mobile Safari, and mobile Chrome. Playwright
covers Chromium, Firefox, and WebKit; the critical journey is also checked
manually in real Safari and mobile browsers.

Required quality checks grow with the implementation:

- Repository initialization: lint, type checking, tests, builds, and PostgreSQL
  health
- P1: room creation, both join paths, token issuance, expiration, and refresh
- P2: REST persistence, Socket.IO authorization, room isolation, offline
  catch-up, stable ordering, and duplicate-event protection
- P3: upload validation, protected download, storage isolation, and failures
- P4: deletion, expiration, cleanup, retry, and idempotency
- P5/P6: responsive behavior, browser coverage, security boundaries, deployment,
  rollback, and complete user journey

Implementation cannot pass a human approval gate solely because automated tests
pass. The acceptance gates in `development-plan.md` remain authoritative.

A future encrypted-room mode may encrypt item content and file data in the
client before upload, leaving the server to store opaque ciphertext. The MVP
does not implement encryption keys, key exchange, encrypted metadata, or
encrypted file handling, and no encryption abstraction is added in advance.

## Deferred Beyond the MVP

- URL join secrets
- Signed download URLs
- User accounts and login
- Permanent rooms and workspaces
- Roles and permissions
- Audit logs
- Search and AI features
- End-to-end encryption
- Offline item creation and queued sending
- Push notifications to disconnected devices
- Access to room history after expiration
- Browser extensions and native mobile applications
