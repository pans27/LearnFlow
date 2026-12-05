# LearnFlow — ECE 1724 Final Report

LearnFlow is a full-stack course workspace for students, instructors, and administrators. It brings announcements, learning resources, assignments, and quizzes into one interface, with searchable PDF text and role-specific assessment workflows.

## Team Information

**Team 24**

| Team member | Student number | Preferred active email |
| --- | --- | --- |
| Huiying Yu | 1012487667 | **huiying.yu@mail.utoronto.ca** |
| Carla Pan | 1005884884 | **carla.pan@mail.utoronto.ca** |
| Xiyue Wang | 1001093791 | **[Add preferred email]** |

## Motivation

Course information is often spread across separate pages and documents. Students may need to open several announcement entries, check different assessment lists, and search lengthy PDFs individually to find one piece of information. Student-created notes can also be difficult to discover and share within a course.

We chose LearnFlow to address these problems through a focused learning platform. A course dashboard provides recent updates and upcoming work, while searchable resources help students find relevant passages inside course PDFs. Instructors use the same workspace to publish content, review submissions, and release grades. Administrators manage accounts and enrollment separately from teaching activities.

## Objectives

Our objectives were to:

- Provide a clear course selection and dashboard flow with announcements, assessments, and resources.
- Support assignments and online quizzes with submission ownership, deadlines, controlled attempts, and instructor grading.
- Make uploaded PDF text searchable within the correct course and visibility boundaries.
- Enforce authentication and course permissions on the backend, including when requests bypass the frontend.
- Deliver a reproducible TypeScript application using React, Express, PostgreSQL, and cloud object storage.

## Technical Stack and Architecture

We use **Option B: separate React frontend and Express backend**, communicating through REST APIs.

| Layer | Implementation |
| --- | --- |
| Frontend | React 19, TypeScript, Vite 7, and React Router 7 |
| Styling and components | Tailwind CSS 4, responsive CSS, Radix UI primitives, and reusable shadcn-style components using class-variance-authority and tailwind-merge |
| Backend | Express 5 and TypeScript, running on Node.js 24 with tsx |
| Relational storage | PostgreSQL 18 with Prisma 7 and committed SQL migrations |
| Cloud storage | Private AWS S3 objects, accessed through the AWS SDK and temporary signed URLs |
| Authentication | Node scrypt password hashes, signed JWT cookies, and revocable PostgreSQL sessions |
| File processing | unpdf text extraction in Node worker threads; PostgreSQL full-text search |
| Local infrastructure | Docker Compose for PostgreSQL and the API; Vite for frontend development |
| API contract | [OpenAPI specification](learnflow-openapi.yaml) |

```mermaid
flowchart LR
    Browser[React frontend] -->|REST and session cookie| API
    subgraph Backend[Backend]
        API[Express API]
        Runner[Async extraction runner<br/>worker thread: unpdf]
    end
    API -->|Prisma and SQL| DB[(PostgreSQL 18)]
    API -->|Uploads and private reads| S3[(AWS S3)]
    Runner -->|PDF bytes| S3
    Runner -->|Pages and job status| DB
    Browser -->|Temporary preview or download URL| S3
```

### Data and request organization

All application tables use one PostgreSQL schema, `learnflow`. Course-owned records carry `course_id`; we do not create a database schema for each course. Composite foreign keys prevent records such as submissions or resource pages from referencing a parent in another course. SQL constraints validate states, dates, attempts, and marks; generated search vectors and a GIN index support page-text search.

Backend requests pass through routing, session/current-user checks, permission checks, body/ID validation, controllers, services, and database functions. Domain types live in `Backend/src/types/`. Controllers format HTTP responses; services coordinate permissions and business rules; database modules contain Prisma operations and the SQL needed for database-specific behavior.

Transactions keep related writes atomic. Targeted locks protect attempt limits, submission replacement, extraction-job claims, and administrator/enrollment invariants. Ordinary course-content writes do not take a course-wide lock. S3 and PostgreSQL cannot share one transaction, so uploads use cleanup attempts when a later database operation fails.

## Features and Course Requirement Coverage

| Requirement or objective | Implemented feature |
| --- | --- |
| TypeScript frontend and backend | React UI and Express server are implemented in TypeScript; small verification scripts use JavaScript |
| React, Tailwind, and a component library | React pages use Tailwind, responsive layouts, and Radix-based reusable components |
| Relational database | PostgreSQL stores accounts, enrollment, content, assessments, submissions, sessions, and extraction jobs |
| Cloud file handling | S3 stores resource PDFs, assignment submissions, and finalized quiz-answer JSON; metadata links objects to database records |
| Separate frontend/backend architecture | REST APIs connect the browser to Express; OpenAPI documents routes, payloads, and errors |
| **Advanced feature 1: authentication and authorization** | Login, required first-password change, revocable sessions, protected pages/APIs, course roles, ownership, and read-only administrator inspection |
| **Advanced feature 2: file handling and processing** | Background PDF parsing produces searchable page text, with bounded processing, persisted job states, and course/visibility-aware full-text search |
| Coherent learning workflow | Course dashboards, announcements, resources, assignments, quizzes, grading, and administration share account and enrollment data |

Accounts are administrator-provisioned: there is **no public self-registration endpoint**. The selected advanced features are authentication/authorization and file processing. Processing status is fetched through HTTP; we do not claim WebSocket updates, PostgreSQL notifications, or real-time collaboration.

### Assessment behavior

Assignments have instructions, visibility, a deadline, a maximum mark, resubmission permission, and grade visibility. Each student retains one current PDF submission. Allowed reuploads replace the current file and timestamp and clear its previous mark. The API permits bonus marks above the maximum. Quiz attempts retain separate history, saved drafts, per-question marks, and private finalized answer files in S3.

Quiz questions support textboxes and multiple choice. Multiple choice can require one selection or allow several. A supplied answer key enables automatic grading; otherwise the instructor grades manually. Choice grading compares the exact option set, ignoring selection order. Keyed text answers use trimmed, case-sensitive equality. The current quiz builder supplies keys for choice questions and leaves short answers for manual grading; the API also supports keyed textboxes and unkeyed choice questions.

Instructors can inspect each student's latest submitted work with their identity. Students cannot access peers' submissions. Answer keys remain private, and unreleased grades are filtered by the API rather than merely hidden in the interface.

## User Guide

Use the real-backend setup below to verify persistence, permissions, S3, and PDF processing. The mock UI is an optional demonstration mode and is not evidence of backend or cloud integration.

### 1. Sign in and change a temporary password

Open `http://127.0.0.1:5173` and sign in using a provisioned account. A new account must replace its temporary password with a different password of 12–128 characters, then sign in again. Logout revokes its server-side session. There is no registration screen.

### 2. Set up users and a course as an administrator

The administrator lands on `/admin`. Under **Users**, create regular instructor/student accounts and record each generated temporary password when it is displayed. Under **Courses & members**, create a course and enroll regular accounts with the appropriate role. Membership can be added or removed in bulk through the administration APIs.

Administrators can archive/reactivate courses and inspect course content, but cannot publish teaching content, submit work, or grade through course APIs. They cannot be enrolled as course members. A regular account with enrollments must be removed from its courses before promotion to administrator. Use separate browser profiles for administrator, instructor, and student sessions during a demonstration.

### 3. Open a course and review its dashboard

After signing in as an enrolled regular account, choose a course from `/courses`. Its dashboard shows up to five recent announcements, five upcoming assessments, and five recent resources. Students see their own submission state. Instructors also see active-assessment submission rates and management controls. Regular users cannot enter archived courses; administrators can inspect them read-only.

### 4. Publish announcements

As an instructor, open **Announcements**, create a title and message, and choose visibility. Visible announcements appear in the student feed and dashboard. Instructors can edit, hide, or delete them. The API supports cursor pagination; student requests do not expose hidden announcements.

### 5. Upload, preview, and search resources

Open **Resources** and upload a PDF with a title. Instructors upload course materials; students upload shared or private notes. The live backend accepts nonempty PDFs up to 10 MB. Resource metadata first shows a pending extraction status; the API-managed runner downloads the private object and parses it in a worker thread. Completed processing stores text by page.

Search for a distinctive phrase from a text-based PDF. Search results show matching page numbers and plain-text snippets, restricted to that course and the caller's resource visibility. Preview opens an inline PDF; download requests an attachment. Both use authorized signed URLs valid for 300 seconds. If previews are blocked, allow pop-ups for the application.

For a privacy check, upload a private note as one student and search for its text as another student. The second account must not receive that resource. Image-only scans remain empty text because OCR is not implemented.

### 6. Create, submit, and grade assignments

As an instructor, open **Assignments**, create a private draft with instructions, deadline, maximum score, and resubmission settings, then use **Publish assignment**. The current UI locks content editing after publication; the backend still permits authorized metadata updates.

As a student, upload a PDF before the deadline. A second upload is accepted only when the instructor permits resubmission. It replaces the current submission rather than adding version history. Submissions at or after `due_at` are rejected, including when the deadline passes during S3 upload.

The instructor opens the submission list, identifies students by name/email, previews or downloads their PDFs, and saves marks. Use **Edit** to change a saved mark and **Publish grades** to release results after current submissions are graded. Students then see their own mark and maximum. The browser score input uses the assignment maximum as its bound; bonus marks above that maximum are supported through the grading API. Assignment grading currently stores a numeric mark without written feedback.

### 7. Create, attempt, and grade quizzes

As an instructor, create a private quiz draft, add questions and point values, configure opening/deadline times and maximum attempts, then publish it. Choose single-choice, multiple-choice, or short-answer questions. Choice questions in the builder require correct options; short answers are manually graded.

As a student, start the quiz, enter answers, save a draft, and resume it before the deadline. Repeated saves reuse one reserved attempt. Finalization makes answers immutable; starting another permitted attempt uses the next attempt number. Attempts cannot exceed the instructor's limit, including under concurrent requests.

Instructors review the latest finalized attempt per student and can inspect known older attempts by ID. Automatically graded question marks are combined with manual marks and optional feedback. An aggregate score is available once every question is graded. Choice-only quizzes can release results immediately; mixed quizzes support instructor release through **Publish grades**. Until release, student responses do not contain marks or feedback. Students can inspect their own attempt history.

## Development Guide

### Prerequisites and configuration

Install **Node.js 24**, npm, Git, and Docker Desktop with Docker Compose. Commands below use PowerShell and assume the repository root as the starting directory. For the TA setup, use the `.env` file emailed separately: save or copy it to `Backend/.env` (create the `Backend` folder if needed). Do not use `Backend/.env.example` for the TA setup; it has no AWS credentials. Keep the emailed file private and do not commit it. The supplied AWS identity needs `s3:PutObject`, `s3:GetObject`, and `s3:DeleteObject` on the configured private bucket. No public bucket access is needed.

| Setting | Purpose |
| --- | --- |
| `PORT`, `DB_PORT` | Host API and PostgreSQL ports; defaults are 3000 and 5432 |
| `DATABASE_URL` | Host-side Prisma connection for local Node development; the template targets the `learnflow` schema |
| `AWS_*` settings above | Private S3 access for uploads, reads, deletion, and signing |
| `JWT_SECRET` | API signing secret; at least 32 characters is required when `NODE_ENV=production` |
| `DEFAULT_ADMIN_EMAIL`, `DEFAULT_ADMIN_PASSWORD` | Optional creation-time seed overrides; otherwise use the default email and a generated temporary password |

The checked-in Compose configuration is for local development and uses the API's development JWT fallback. A production deployment must explicitly inject `JWT_SECRET` into the API environment and use HTTPS; it must not rely on a frontend variable or assume Compose forwards every backend `.env` value. Never put secrets in `VITE_*` variables, which are browser-visible.

### Start PostgreSQL and the Docker API

```powershell
cd Backend
docker compose up -d --build --wait
docker compose exec -T api npm run db:seed
Invoke-RestMethod http://127.0.0.1:3000/api/health
docker compose exec -T api npm run db:check
```

Startup applies committed Prisma migrations before launching Express. The seed creates `admin@learnflow.local` if absent and prints a generated temporary password only on creation. If `DEFAULT_ADMIN_PASSWORD` is set in `Backend/.env`, that value is used as the initial password, and the administrator must still change it at first login. This setting only applies when creating the account. Re-running the seed preserves an existing account and password; it is not a password-recovery command. A fresh seed creates only the administrator, not demonstration courses or student/instructor accounts.

PostgreSQL data persists in the named `postgres18_data` volume. `docker compose down` stops the stack while preserving that volume; do not add `-v` when retaining data. Rebuild the API after backend source or dependency changes. Use `docker compose logs api` to inspect startup and processing errors. `/api/health` checks HTTP liveness; `db:check` verifies the database connection separately.

### Start the real frontend in another terminal

```powershell
cd Frontend
npm ci
Copy-Item .env.example .env.local
```

Set `Frontend/.env.local` to the following local frontend settings (the backend `.env` is separate):

```dotenv
VITE_USE_MOCK=false
VITE_API_BASE_URL=/api
API_PROXY_TARGET=http://127.0.0.1:3000
```

```powershell
npm run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Open `http://127.0.0.1:5173`. Vite proxies `/api` to Express so the browser can use its session cookie. Check the connection with `Invoke-RestMethod http://127.0.0.1:5173/api/health`. If changing the API port, change `API_PROXY_TARGET` and restart Vite. If changing the database host port, update host-side `DATABASE_URL`; the API container still connects to `db:5432`.

Setting `VITE_USE_MOCK=true` enables the separate mock demonstration. Its demo accounts do not authenticate against PostgreSQL, and its looser file behavior must not be confused with live PDF support.

### Run the backend directly during development

From `Backend`, with Node 24 and the local `.env` configured:

```powershell
docker compose stop api
docker compose up -d --wait db
npm ci
npm run prisma:generate
npm run db:deploy
npm run db:seed
npm run dev
```

Use `db:deploy` for existing migrations; `db:migrate` is for authoring a new development migration. Do not initialize a fresh instance by manually running the historical root SQL files: committed migrations include the current schema and PostgreSQL-specific constraints/indexes.

### Verification

Backend checks, from `Backend`:

```powershell
npm ci
npm run prisma:generate
npm run typecheck
$env:TEST_DATABASE_URL = 'postgresql://learnflow:learnflow_dev@localhost:5432/learnflow'
npm test
```

The PostgreSQL test role needs permission to create/drop databases. Integration tests create and remove uniquely named test databases; they do not clear application tables. Without `TEST_DATABASE_URL`, database integration tests skip. S3 integration tests mock SDK calls, so automated success does not prove that a supplied AWS key can access its bucket.

Frontend checks, from `Frontend`:

```powershell
npm run build
npm test
```

For this report, verification on **December 3, 2026** passed the backend typecheck and **92 tests with none skipped**, the frontend production build, and all five frontend check scripts. Coverage includes sessions, cross-course integrity, permissions, concurrent attempt limits, resubmission/deadline behavior, grade privacy, PDF parsing in real worker threads, extraction job transitions, and search visibility.

For a live walkthrough, provision an instructor and two students, enroll them, and perform the announcement, assignment, quiz, and PDF-search steps above. Confirm that grades stay hidden until release, a late submission fails, and a student's private PDF is absent from another student's search. Live S3 upload, preview, download, and extraction require the real bucket credentials and should be demonstrated separately from mocked tests.

### Credential handoff

**Credentials sent to TA: Not yet sent.**

The locally ignored `submission-credentials.md` organizes the configuration and account credentials needed for evaluation. Complete its placeholders, place it in a password-protected `.zip` or `.tar.gz` archive, and send the archive to **xindan.zhang@mail.utoronto.ca**. Send its password in a separate email, as required by the course instructions. After both emails are sent, update this status. Do not commit the credential file, archive, passwords, or access keys.

### Deployment information

The reproducible deployment described here is the local Docker API/PostgreSQL stack with a Vite frontend. **No hosted application URL has been supplied for this report.** If a public deployment is included in the submission, add its URL and hosting details here. A production host also needs frontend static hosting, an API reverse proxy, HTTPS, appropriate secrets, and database/network configuration; the development proxy is not a production deployment.

## AI Assistance and Verification

AI assistance supported architecture exploration, API/database scaffolding, shared query refactoring, integration debugging, tests, and documentation. Suggestions were checked against source code, project constraints, actual request behavior, and the team's requested policies rather than accepted as authoritative.

A representative limitation was overly broad locking: early generated code coordinated ordinary content writes through a course-row lock. That was unnecessary for independent announcement/resource operations. The implementation was revised to use ordinary transactions and targeted locks for specific invariants, while retaining permission and status checks. Another documentation limitation was valid YAML aliases and nullable enums that still caused the API editor's lint checks to fail; schemas were expanded and checked without changing allowed null responses.

Concrete prompts, summarized responses, corrections, and verification evidence are recorded in [ai-session.md](ai-session.md). The report does not claim that automated tests replace live cloud or multi-account browser verification.

## Individual Contributions

The following summarizes substantive implementation commits rather than counting merges or lines of code.

| Member | Contributions supported by Git history | Representative commits |
| --- | --- | --- |
| Huiying Yu | React frontend and mock foundation; authentication/admin integration; course navigation and announcements; live assignment/quiz workflows, grading UI, preview handling, component/layout styling, frontend checks, and administrator account separation | `2415f9b`, `186b21c`, `4bd7eff`, `2b58f8d`, `f8e81a5`, `6361abe` |
| Carla Pan | Express/TypeScript and Prisma setup; single-schema database design and integrity rules; course/admin, announcement, assignment, and quiz APIs; grading and shared dashboard queries; extraction framework/thread integration; backend tests and API documentation | `6eae9e6`, `e1e28b8`, `2bbb12a`, `b7936a1`, `1757ab4`, `58b9ae4`, `2168564`, `b4a2741`, `311a4a8` |
| Xiyue Wang | Password hashing, JWT/database session authentication, protected auth flows and tests; S3 upload/download infrastructure; unpdf text-layer extraction and processing limits; PostgreSQL page-text search and related tests/integration | `7209979`, `d8dd1a6`, `ff7f846` |

Integration work overlaps: frontend changes exercised backend contracts, backend changes exposed interface mismatches, and authentication/storage behavior required coordination across layers. The implementation record, not the proposal's planned task division, is the basis for this summary.

## Lessons Learned and Concluding Remarks

**Shared contracts matter.** UI-friendly string IDs, database integer IDs, question selection formats, and hidden-grade behavior needed explicit adapters. A documented API and executable checks made those boundaries easier to review.

**Permissions and integrity solve different problems.** Frontend controls guide users, backend authorization protects operations, and foreign keys/checks protect stored relationships. None substitutes for the others. Distinguishing administrators from teaching participants also made course responsibilities clearer.

**Concurrency must be tied to an invariant.** Attempt limits and replacement rules need coordination; unrelated content edits should not serialize an entire course. Rechecking availability after an external upload prevents committing work whose deadline or permission changed during the request.

**Cloud files and database rows have separate failure modes.** Persisted jobs, bounded worker threads, and explicit cleanup paths improve reliability, but there is no atomic transaction across S3 and PostgreSQL. Automatic recovery of jobs interrupted in `processing`, durable failed-object cleanup, OCR, and production deployment hardening remain limitations. Processing updates use polling, not live push notifications.

LearnFlow implements the selected stack and two advanced features through connected course workflows. The final scope favors enforceable permissions, reproducible local setup, and tested assessment/file behavior over a larger collection of loosely integrated features.

## Video Demo

**Video URL: [Add the 2–5 minute demo URL before submission].**

Record with team members' own voices; do not use AI-generated narration. Show account/course setup, an instructor/student assessment flow, grade release, and a real PDF upload/search/preview. Include the application URL or localhost context and ensure the instructor and TAs can access the video without requesting permission.
