# DropShelf MVP Development Plan

Planning basis: the approved [Product Requirements](./product-requirements.md)
and [Technical Decisions](./technical-decisions.md).

This plan is intentionally scoped as a Full Stack Open learning project and
portfolio application. It covers anonymous temporary rooms, content transfer,
real-time synchronization, expiration, and cleanup. Post-MVP features must not
enter implementation without an explicit scope change.

## 1. Delivery Sequence

```text
Document approval
  -> P0 technical review
  -> P0.1 repository foundation
  -> P0.2 static frontend prototype
  -> P1 room implementation
  -> P2-P6 implementation and release
```

| Phase | Name | Core Objective | Dependencies | Human Approval |
|---|---|---|---|---|
| D0 | Document Approval | Freeze product scope, technical decisions, and delivery plan | None | Required |
| P0 | Technical Review and Foundation | Validate architecture, initialize the repository, and approve the static prototype | D0 | Required |
| P1 | Temporary Rooms and Invitations | Complete room creation, sharing, joining, and anonymous room authorization | P0 | Required |
| P2 | Persistent Items, Bidirectional Collaboration, and Real-Time Sync | Deliver online real-time updates and offline catch-up | P1 | Required |
| P3 | Image and File Transfer | Support upload, preview, download, and synchronized file items | P1, P2 | Required |
| P4 | Deletion, Expiration, and Cleanup | Establish the complete temporary-data lifecycle | P2, P3 | Required |
| P5 | Responsive Design, Security, and Reliability | Reach the quality baseline for public portfolio testing | P1-P4 | Required release gate |
| P6 | Integration, Acceptance, and Release | Validate the full journey and prepare the release candidate | P5 | Required |

## 2. D0: Document Approval

### Objective

Confirm what will be built and how it will be built before initializing the
applications.

### Functions and Decisions

- Confirm MVP features and exclusions
- Confirm the three-part room access model:
  - Room ID
  - Access Code
  - Room Access Token
- Confirm that no URL join secret is included
- Confirm offline catch-up and bidirectional room participation
- Confirm stack, storage, Docker, CI, security, and deployment boundaries
- Confirm development phases and human approval gates

### Expected Modification Scope

- `docs/product-requirements.md`
- `docs/technical-decisions.md`
- `docs/development-plan.md`

### Acceptance Criteria

- The three documents are internally consistent
- Every MVP feature belongs to an implementation phase
- Room ID, Access Code, and Room Access Token responsibilities are unambiguous
- No post-MVP functionality appears as a required deliverable
- Open technical decisions are listed for H0

### Dependencies

None. D0 blocks all project initialization.

### Human Confirmation H-D0

The project owner approves all three documents. If product requirements do not
change, `product-requirements.md` does not need to be rewritten.

## 3. P0: Technical Review and Project Foundation

P0 has three ordered subphases. Business functionality must not begin before
all three are accepted.

### P0-A: Technical Review

Status: approved on 2026-07-14.

#### Objective

Resolve implementation choices that affect the repository foundation or P1.

#### Functions and Decisions

- Frontend, backend, database, ORM, real-time, validation, and test stack
- Repository and package-management structure
- Room, item, file, token, and expiration data models
- REST and Socket.IO responsibilities
- Room ID generation
- Access-code character set, collision handling, and rate limiting
- Opaque Room Access Token generation, hashing, storage, and expiration
- `sessionStorage` behavior and rejoin flow
- File-size, room-capacity, upload-type, and preview limits
- Local disk abstraction and production S3-compatible storage
- Docker Compose PostgreSQL setup
- Backend production Docker image schedule
- CI check scope
- HTTPS, WSS, encryption-at-rest, and security boundaries
- Provisional deployment targets

Approved implementation decisions include:

- Node.js 24 LTS, PostgreSQL 17, npm workspaces, and one root lock file
- UUID v4 Room and Item IDs
- Uppercase six-character Access Codes excluding `0`, `O`, `1`, and `I`
- Opaque 256-bit Room Access Tokens stored as SHA-256 hashes
- Equal room-level capabilities for all valid participants, including deletion
- A maximum of 500 items per room with stable snapshot ordering
- Offline catch-up through authenticated Socket.IO subscription followed by a
  REST snapshot merged by Item ID
- The confirmed file limits and preview matrix in `technical-decisions.md`
- Backend cleanup at startup and every 15 minutes
- Final cloud-provider selection deferred until before P5

#### Expected Modification Scope

- Technical diagrams or API/event contract notes in `docs/`
- No application business code

#### Acceptance Criteria

- All choices required for repository initialization are resolved
- The URL and access-code join flows are specified
- Token validation requirements cover REST, Socket.IO, upload, and download
- Environment-variable groups are identified without committing secrets
- Initial CI commands are known
- Docker and PostgreSQL versions are known

#### Human Confirmation H0-A

The project owner confirms the stack, three-part room access model, file limits,
storage strategy, Docker scope, CI commands, and deployment assumptions.

### P0-B: Repository Foundation

#### Objective

Create a clean, testable project skeleton without implementing room business
logic.

#### Functions

- React, TypeScript, Vite, and React Router frontend skeleton
- Node.js 24 LTS, Express, and TypeScript backend skeleton
- npm workspaces for `frontend` and `backend` with one root lock file
- Separate backend `app.ts` and `server.ts`
- `GET /api/health`
- Strict TypeScript configuration
- ESLint and Prettier
- Vitest, React Testing Library, and Supertest configuration
- Root environment-variable example
- Docker Compose PostgreSQL 17 with named volume and health check
- Initial GitHub Actions CI workflow
- Repository-level `AGENTS.md`
- Environment examples for the approved backend, frontend, and PostgreSQL
  variables

The foundation explicitly excludes Prisma business schemas, room APIs, Room
Access Tokens, Socket.IO, QR generation, file upload, production deployment,
and the backend production Dockerfile.

#### Expected Modification Scope

- `frontend/`
- `backend/`
- `.github/workflows/`
- `docker-compose.yml`
- `.env.example` and application environment examples
- `.gitignore`
- `AGENTS.md`
- `README.md`

Existing requirements and approved decisions must not be overwritten.

#### Acceptance Criteria

- Frontend and backend dependencies install successfully
- Both applications pass lint and type checking
- Configured tests pass
- Both production builds complete
- PostgreSQL starts through Docker Compose and reports healthy
- The backend health endpoint responds successfully
- Initial CI runs the agreed checks and deploys nothing
- Root `lint`, `typecheck`, `test`, and `build` commands work consistently
- No P1 business behavior is implemented

#### Dependencies

Depends on P0-A approval.

#### Human Confirmation H0-B

Review the created structure, dependencies, checks, and Docker verification
before frontend prototype work begins.

### P0-C: Static Frontend Prototype

#### Objective

Validate the main mobile and desktop interaction flow before API integration.

#### Functions

- Landing page
- Create-room form
- Join-by-code form
- Room page layout
- Static invitation panel for URL, QR code, and access code
- Static composer and representative text, link, image, and file cards
- Loading, empty, error, and expired-state prototypes
- Responsive navigation and layout

Static data is permitted. No REST integration, token implementation, Socket.IO,
real upload, download, deletion, or cleanup is included.

#### Expected Modification Scope

- Frontend routes, pages, components, styling, and component tests
- Prototype documentation or screenshots if needed
- No backend business modules or database migrations

#### Acceptance Criteria

- The complete intended UI flow can be reviewed without a backend
- Mobile and desktop layouts are understandable
- All four item types have an approved representation
- Invitation and join actions have clear hierarchy
- Loading, empty, error, and expired states are represented
- Prototype-only data is clearly separated from later production integration

#### Dependencies

Depends on P0-B completion.

#### Human Confirmation H0-C

The project owner approves the frontend flow, responsive direction, room layout,
content cards, and state designs. Approval unlocks P1.

## 4. P1: Temporary Rooms and Invitations

### Objective

Complete the first real end-to-end flow: create a room, share it, and join it
from another browser or device.

### Functions

- Anonymous room creation
- Custom room name
- Expiration selection: 1 hour, 24 hours, or 7 days
- High-entropy Room ID and share URL
- Six-character Access Code
- QR code containing the share URL
- Join by Room ID/share URL
- Join by Access Code
- Room Access Token issuance after creation or successful joining
- Token hashing and room-scoped authorization middleware
- Token persistence in `sessionStorage`
- Refresh recovery and rejoin after invalid/expired token
- Room name and remaining lifetime
- Invalid, not-found, expired, and unauthorized states
- Rate limiting on join endpoints

There is no URL join secret.

### Expected Modification Scope

- Create, join, invitation, and room frontend integration
- Room routes and API client
- Room and Room Access Token Prisma models and migrations
- Create, URL-join, code-join, and room-metadata endpoints
- Access-code generator and collision handling
- Token generator, hashing, validation, and expiration
- Join rate limiting
- Unit, API integration, and frontend tests

### Acceptance Criteria

- A user creates a room without registration or login
- Name and expiration are saved correctly using server time
- Creation returns a share URL, QR code, Access Code, and Room Access Token
- Another browser joins through the share URL
- Another browser joins through the Access Code
- Both join paths issue room-scoped tokens
- A normal page `GET` does not issue a token
- Token validity never exceeds room validity
- Refresh restores a valid token from `sessionStorage`
- Missing, invalid, expired, and wrong-room tokens reveal no room contents
- Access-code collisions cannot route users to the wrong room
- Access-code join allows no more than 10 failed attempts per IP per 15 minutes
- Room-ID join allows no more than 60 attempts per IP per 15 minutes
- Room Access Tokens contain 256 random bits and only their SHA-256 hashes are
  stored
- Every valid participant can retrieve the room Access Code and can add or
  delete room items
- Mobile and desktop creation and joining work

### Dependencies

Depends on P0-C approval. P1 blocks P2, P3, and P4.

### Human Confirmation H1

Review room creation, URL/QR/code sharing, both join paths, refresh, rejoin,
expiration wording, error states, and mobile/desktop usability.

## 5. P2: Persistent Items, Bidirectional Collaboration, and Real-Time Synchronization

### Objective

Transfer text and links instantly between devices without manual refresh.

### Functions

- Text and link item creation
- Item list and timestamps
- Copy text; open or copy links
- REST initial loading and persistence
- Authenticated Socket.IO connection and room subscription
- Item-created notifications
- Reconnect recovery through REST
- Sending, loading, failure, and retry states
- Duplicate-event protection
- Safe rendering of user content
- PostgreSQL-backed room item history
- Bidirectional contribution from all authorized room participants
- Offline catch-up after initial connection or reconnection
- REST snapshot and Socket.IO event reconciliation
- Stable item-ID deduplication
- Deterministic item ordering
- Maximum of 500 items per room

### Expected Modification Scope

- Room composer, text card, link card, and item list
- Clipboard and safe-link behavior
- Item Prisma model and migration
- Item listing and creation endpoints
- Socket.IO server and client
- Token-authenticated room subscription
- Query synchronization and reconnect handling
- Stable `createdAt ASC, id ASC` ordering
- Unit, API integration, and multi-client tests

### Acceptance Criteria

- Valid text and links can be sent and retrieved
- Other devices receive new items without refresh
- One room never receives another room's events
- REST and Socket.IO operations require the appropriate Room Access Token
- A client cannot subscribe to a room different from its token scope
- Reconnect restores server state without duplicates
- Invalid and oversized input is rejected clearly
- User content cannot execute scripts
- Production real-time connections use WSS
- Successfully created items are persisted before real-time events are emitted
- A device may disconnect while another device creates multiple items
- When the disconnected device returns before room expiration, it retrieves
  every missed item through REST
- After catch-up, the device continues receiving new Socket.IO events
- Items created during the REST-to-Socket.IO transition are not lost
- Merging the REST snapshot with concurrent events creates no duplicate items
- Items have deterministic `createdAt ASC, id ASC` ordering
- The room rejects item 501 with a clear capacity error
- Two or more authorized devices can contribute items to the same room
- Restarting or temporarily disconnecting Socket.IO does not remove persisted
  room items
- Deleted or expired content is not restored during catch-up
- Offline item creation and queued sending are not implemented

### Dependencies

Depends on P1. Provides the event foundation for P3 and P4.

### Human Confirmation H2

Perform a two-device review of latency, input behavior, copy/open actions,
refresh, reconnect, failure, and retry behavior.

The required manual scenario is:

1. Devices A and B join the same room.
2. Device B disconnects or closes the page.
3. Device A creates text, link, and other items.
4. Device B returns before the room expires.
5. Device B retrieves every item created while it was offline.
6. Device A creates another item.
7. Device B receives it through Socket.IO in real time.
8. No item is missing, duplicated, or incorrectly ordered.
9. Device B contributes an item and Device A receives it.

## 6. P3: Image and File Transfer

### Objective

Support protected image and file transfer across devices.

### Functions

- Image and file selection
- Upload progress, success, failure, and retry
- Image preview
- Preview for explicitly supported file types
- Metadata display for other allowed files
- Authenticated download through the backend
- Real-time upload-completed notification
- File-type, size, and room-capacity validation
- Private S3-compatible production storage
- Inline JPEG, PNG, and WebP preview
- Authenticated PDF preview and escaped plain-text preview
- ZIP metadata and download without inline preview

### Expected Modification Scope

- File picker, upload progress, image card, file card, and preview UI
- Upload, metadata, and protected download endpoints
- File metadata model and migration
- Storage abstraction plus local and production adapters
- Storage-key generation and validation
- Upload-completed Socket.IO event
- Upload, preview, download, isolation, and failure tests

### Acceptance Criteria

- Allowed files within limits upload successfully
- JPEG, PNG, and WebP images preview inline
- PDF previews through an authenticated request
- Plain text previews only as escaped text
- ZIP displays metadata and downloads without inline preview
- HTML, JavaScript, SVG, executable files, and unlisted types are rejected
- Other allowed files show metadata and download correctly
- Upload and download require a valid token for the file's room
- Downloaded content matches uploaded content
- Production files use private object storage, not container-local disk
- Storage keys never contain raw original filenames
- Failed uploads create no ghost items
- Limit and network errors are clear
- A single file cannot exceed 10 MB and room file storage cannot exceed 100 MB
- Other devices receive completed file items
- Mobile browsers can choose photos and files

### Dependencies

Depends on P1 authorization and P2 item/event architecture. P4 file cleanup
depends on P3.

### Human Confirmation H3

Confirm actual limits, preview types, card design, upload progress, retry and
failure behavior, and mobile/desktop file selection.

## 7. P4: Deletion, Expiration, and Automatic Cleanup

### Objective

Complete the temporary-data lifecycle.

### Functions

- Delete all supported item types
- Real-time deletion notification
- Expired-room blocking
- Background cleanup of rooms, tokens, items, metadata, and stored objects
- Idempotent cleanup and retry
- Cleanup logging
- Cleanup at backend startup and every 15 minutes

### Expected Modification Scope

- Delete controls and confirmation behavior
- Protected delete endpoint
- Item-deleted Socket.IO event
- Expiration middleware
- Background cleanup job
- Database cascading and object deletion
- Retry, idempotency, logging, and lifecycle tests

### Acceptance Criteria

- Every item type can be deleted with valid room authorization
- Deletion synchronizes to other devices
- Repeated deletion remains safe
- Expired rooms reject REST, Socket.IO, upload, and download access
- All expired room data and objects are eventually removed
- Cleanup is idempotent and does not affect unrelated rooms
- Temporary failures can be retried
- Server time is authoritative
- Cleanup failures are traceable without logging credentials
- Request authorization rejects expired rooms immediately without waiting for
  the cleanup interval
- Missing storage objects are treated as an idempotent cleanup success

### Dependencies

Depends on P2 items/events and P3 storage. P5 final security validation depends
on P4.

### Human Confirmation H4

Create a short-lived room, add all four item types, delete selected items,
confirm multi-device synchronization, trigger expiration, and verify cleanup in
the UI, PostgreSQL, and object storage.

## 8. P5: Responsive Design, Security, and Reliability

### Objective

Raise the integrated project to a credible public portfolio quality baseline.

### Functions

- Mobile, tablet, and desktop refinement
- Loading, empty, offline, expired, and error states
- Input and file validation enforcement
- Room and storage isolation
- Join, API, and upload rate limits
- CORS and security headers
- HTTPS and WSS validation
- Token expiration and rejoin behavior
- Health checks and structured logs
- Browser, accessibility, and performance checks
- Backend production Dockerfile
- Expanded GitHub Actions CI
- Deployment rehearsal

Signed download URLs, URL join secrets, accounts, roles, and audit logs remain
out of scope.

### Expected Modification Scope

- Responsive styling and accessibility
- Error boundary and offline/reconnect UI
- Validation and rate-limit middleware
- Security headers and CORS configuration
- Logging and health checks
- Backend production Dockerfile
- CI integration-test and build enforcement
- Browser, performance, security, and failure-mode tests
- Deployment configuration required for rehearsal

### Acceptance Criteria

- Core actions work on target desktop and mobile browsers
- Automated browser checks cover Chromium, Firefox, and WebKit; the critical
  journey is manually checked in real Safari and mobile browsers
- No major layout overflow or unusable touch target remains
- Cross-room REST, Socket.IO, upload, download, and deletion access is blocked
- Token expiration and room expiration are enforced consistently
- Text and filenames cannot execute scripts
- File, capacity, and rate limits work
- Private object-storage access works through the authenticated backend
- HTTPS and WSS work in a production-like environment
- Network and service failures produce understandable feedback
- Critical errors and cleanup failures are traceable
- Backend production image builds and starts successfully
- CI passes lint, type checking, tests, and builds
- Agreed accessibility and performance baselines pass

### Dependencies

Depends on P1-P4 feature stability. Blocks P6.

### Human Confirmation H5

Product and engineering review responsive usability, browsers, accessibility,
security boundaries, limits, failure states, Docker, CI, and deployment
readiness. H5 is a mandatory release gate.

## 9. P6: Integration, Acceptance, and Release Preparation

### Objective

Validate the complete MVP journey and produce a release candidate. No new
business functionality is introduced here.

### Functions

- End-to-end and regression testing
- Multi-device and multi-browser testing
- Deployment and database migration validation
- HTTPS, WSS, PostgreSQL, and object-storage validation
- Monitoring and cleanup checks
- Release checklist and rollback procedure
- User and troubleshooting documentation
- Final MVP-scope audit

### Expected Modification Scope

- Playwright and regression suites
- Deployment and migration documentation
- Release, monitoring, rollback, and troubleshooting checklists
- User guide
- Acceptance defects only

### Acceptance Criteria

The following journey passes:

1. Create a room anonymously with a name and lifetime.
2. Receive a share URL, QR code, and six-character Access Code.
3. Join from a second device through both supported paths.
4. Send text, a link, an image, and a file from the first device.
5. Verify that the second device receives all items in real time.
6. Disconnect the second device.
7. Create additional items from the first device while the second device is offline.
8. Reconnect the second device before the room expires.
9. Verify that the second device retrieves every item created while it was offline.
10. Verify that the second device resumes receiving new items in real time after catch-up.
11. Contribute an item from the second device and verify that the first device receives it.
12. Verify that catch-up and real-time synchronization produce no missing or duplicate items.
13. Copy text and links; preview or download supported files.
14. Delete an item and observe synchronized deletion.
15. Allow the room to expire and confirm access is rejected.
16. Confirm that room records, access tokens, items, file metadata, and stored objects are cleaned.


Release additionally requires:

- No critical core-journey or cross-room authorization defect
- GitHub Actions passing on the release commit
- Docker Compose PostgreSQL starting and becoming healthy
- Target-environment migrations succeeding
- Backend production image building and starting
- Deployed backend health check passing
- Frontend and backend deployments succeeding
- HTTPS and WSS working
- Production uploads using private object storage
- Logging and cleanup monitoring working
- Tested release and rollback steps
- No unapproved post-MVP feature in the release

### Dependencies

Depends on H5 approval. Failed criteria return to the relevant implementation
phase for correction and targeted regression.

### Human Confirmation H6

The project owner approves the complete journey, known-issue list, scope,
expiration and cleanup behavior, deployment, rollback, and release candidate.

## 10. Dependency Map

```mermaid
flowchart LR
    D0["D0 Documents"] --> P0A["P0-A Technical Review"]
    P0A --> P0B["P0-B Repository Foundation"]
    P0B --> P0C["P0-C Frontend Prototype"]
    P0C --> P1["P1 Rooms and Invitations"]
    P1 --> P2["P2 Persistent Items and Real-Time Sync"]
    P1 --> P3["P3 Images and Files"]
    P2 --> P3
    P2 --> P4["P4 Deletion, Expiration, and Cleanup"]
    P3 --> P4
    P4 --> P5["P5 Responsive, Security, and Reliability"]
    P5 --> P6["P6 Integration and Release"]
```

The primary critical path is:

```text
D0 -> P0-A -> P0-B -> P0-C -> P1 -> P2 -> P3 -> P4 -> P5 -> P6
```

P3 UI exploration may begin after the P2 item/event contract stabilizes, but
file integration still depends on P2. Selected P5 security work may begin
earlier, but final validation waits for P4.

## 11. Human Approval Summary

| Gate | Confirmation | If Rejected |
|---|---|---|
| H-D0 | Requirements, technical decisions, and plan | Do not initialize applications |
| H0-A | Architecture and technical boundaries | Resolve decisions before foundation work |
| H0-B | Repository skeleton, dependencies, Docker, and CI | Correct foundation before prototype |
| H0-C | Static frontend flow and responsive direction | Revise prototype before P1 |
| H1 | Create, share, join, token, and expiration flow | Return to P1 |
| H2 | Text, link, and two-device real-time experience | Return to P2 |
| H3 | Upload, preview, download, and limits | Return to P3 |
| H4 | Deletion, expiration, and real cleanup | Return to P4 |
| H5 | Responsive, security, reliability, and deployment readiness | Block release |
| H6 | Complete MVP journey and release candidate | Release only after approval |

Every listed gate is mandatory. A gate confirms the current phase; it does not
authorize post-MVP scope expansion.

H0-A was approved on 2026-07-14. The next phase is P0-B Repository Foundation.

## 12. MVP Scope Guardrails

The following require a separate post-MVP decision:

- URL join secret
- Signed download URLs
- User accounts, login, OAuth, roles, and permissions
- Permanent rooms and workspaces
- Search, semantic search, and AI classification
- Product scraping
- Browser extensions and native applications
- End-to-end encryption
- Offline item creation and queued sending
- Push notifications to disconnected devices
- Access to room history after expiration
- Audit logs
- Billing and usage plans
