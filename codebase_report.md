# AttendEase — Codebase Analysis Report

> **Project**: Automated Student Attendance Monitoring and Analytics System
> **Repository**: `AMS-ag` · **Generated**: 2026-05-01

---

## 1. Executive Summary

AttendEase is a **full-stack web application** for real-time student attendance tracking using **rotating QR codes**. Teachers create classes, start timed attendance sessions that display auto-refreshing QR codes, and students scan those codes on their phones to mark attendance. The system includes analytics features like session history, per-class attendance summaries, and at-risk student identification.

| Metric | Value |
|---|---|
| Total source files (excl. deps) | ~72 |
| Lines of code (JS/TS/TSX/CSS) | ~6,883 |
| Backend framework | Express 5 + Sequelize 6 |
| Frontend framework | Next.js 16 (App Router) + React 19 |
| Database | PostgreSQL |
| Styling | Tailwind CSS v4 |

---

## 2. Architecture Overview

```mermaid
graph TB
    subgraph Frontend["Frontend — Next.js 16 (App Router)"]
        LP["Landing Page"]
        Auth["Login / Register"]
        TD["Teacher Dashboard"]
        CD["Class Detail + QR"]
        SD["Student Dashboard"]
        SC["QR Scanner"]
        JC["Join Class"]
    end

    subgraph Backend["Backend — Express 5 REST API"]
        AR["Auth Routes"]
        CR["Class Routes"]
        SR["Session Routes"]
        ATR["Attendance Routes"]
        UR["User Routes"]
        STR["Student Routes"]
    end

    subgraph Database["PostgreSQL"]
        Users["users"]
        Classes["classes"]
        Sessions["sessions"]
        SessionTokens["session_tokens"]
        Attendances["attendances"]
        StudentClasses["student_classes"]
    end

    Frontend -->|"axios + JWT"| Backend
    Backend -->|"Sequelize ORM"| Database
```

The system follows a classic **client–server** architecture:

- **Frontend** (port 3000): Next.js App Router with client-side rendering for interactive pages, Axios HTTP client with JWT interceptors, and TailwindCSS styling.
- **Backend** (port 5000): Express.js REST API with Sequelize ORM, JWT authentication, role-based access control, and auto-schema sync (`sequelize.sync({ alter: true })`).
- **Database**: PostgreSQL (`ams_db`) with 6 tables and well-defined foreign key relationships.

---

## 3. Database Schema

```mermaid
erDiagram
    users ||--o{ classes : "teacherId (owns)"
    users ||--o{ student_classes : "studentId"
    classes ||--o{ student_classes : "classId"
    users ||--o{ attendances : "userId"
    users ||--o{ sessions : "createdBy"
    classes ||--o{ sessions : "classId"
    classes ||--o{ attendances : "classId"
    sessions ||--o{ attendances : "sessionId"
    sessions ||--o{ session_tokens : "sessionId"

    users {
        UUID id PK
        STRING name
        STRING email UK
        STRING password
        ENUM role "student | teacher | admin"
        BOOLEAN isActive
    }

    classes {
        UUID id PK
        STRING className
        STRING department
        STRING year
        STRING division
        STRING classCode UK
        UUID teacherId FK
    }

    student_classes {
        UUID id PK
        UUID studentId FK
        UUID classId FK
    }

    sessions {
        UUID id PK
        UUID classId FK
        STRING lecture
        INTEGER duration
        UUID createdBy FK
        DATE expiresAt
        BOOLEAN isActive
    }

    session_tokens {
        UUID id PK
        UUID sessionId FK
        STRING token
        DATE expiresAt
        BOOLEAN isValid
    }

    attendances {
        UUID id PK
        UUID userId FK
        UUID sessionId FK
        UUID classId FK
        STRING lecture
        DATEONLY date
        ENUM status "present | absent | late"
    }
```

### Key Design Decisions

| Decision | Detail |
|---|---|
| **UUIDs everywhere** | All primary keys use `UUIDV4` — good for distributed systems, avoids enumeration attacks |
| **Unique constraints** | `(user_id, session_id)` on attendances prevents double-marking; `(student_id, class_id)` on enrollments |
| **Indexes** | 4 indexes on `attendances` for efficient queries by user, session, class, and date |
| **Password scoping** | Default scope excludes password; explicit `withPassword` scope for login |
| **Bcrypt hashing** | Passwords hashed with salt round 10 via Sequelize `beforeCreate`/`beforeUpdate` hooks |

---

## 4. Backend — Detailed Breakdown

### 4.1 API Surface

#### Authentication (`/api/auth`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/register` | Public | Create account, returns JWT + user data |
| POST | `/login` | Public | Authenticate, returns JWT + user data |

#### Classes (`/api/classes`)

| Method | Endpoint | Auth | Role | Description |
|---|---|---|---|---|
| GET | `/` | ✅ | teacher/admin | List teacher's classes |
| GET | `/:id` | ✅ | teacher/admin | Get class with enrolled students |
| POST | `/` | ✅ | teacher/admin | Create class (auto-generates 6-char code) |
| POST | `/join` | ✅ | student | Join class via code |
| GET | `/:classId/at-risk` | ✅ | teacher/admin | Students with <75% attendance |

#### Sessions (`/api/session`)

| Method | Endpoint | Auth | Role | Description |
|---|---|---|---|---|
| POST | `/` | ✅ | teacher/admin | Create timed session + first token |
| POST | `/:id/token` | ✅ | teacher/admin | Rotate QR token (invalidates old) |
| PUT | `/:id/end` | ✅ | teacher/admin | End session manually |
| GET | `/class/:classId` | ✅ | teacher/admin | Session history with present/absent counts |

#### Attendance (`/api/attendance`)

| Method | Endpoint | Auth | Role | Description |
|---|---|---|---|---|
| POST | `/` | ✅ | any | Mark attendance (QR or manual) |
| GET | `/` | ✅ | any | Paginated list with filters |
| GET | `/user/:userId` | ✅ | any | User's records with date range |
| GET | `/session/:sessionId` | ✅ | teacher/admin | Full session results (present/absent lists) |
| PUT | `/session/:sessionId` | ✅ | teacher/admin | Bulk update attendance |
| GET | `/class/:classId/me` | ✅ | any | Student's own class attendance |
| GET | `/summary/me` | ✅ | any | Per-class summary for student |
| PUT | `/:id` | ✅ | teacher/admin | Update single record |
| DELETE | `/:id` | ✅ | admin | Delete single record |

#### Users (`/api/users`)

| Method | Endpoint | Auth | Role | Description |
|---|---|---|---|---|
| GET | `/` | ✅ | admin/teacher | Paginated user list |
| GET | `/:id` | ✅ | admin/teacher | User with attendances |
| POST | `/` | ✅ | admin | Create user |
| PUT | `/:id` | ✅ | admin | Update user |
| DELETE | `/:id` | ✅ | admin | Delete user |

#### Student (`/api/student`)

| Method | Endpoint | Auth | Role | Description |
|---|---|---|---|---|
| GET | `/classes` | ✅ | student | List enrolled classes |

### 4.2 Security Model

| Layer | Implementation |
|---|---|
| **Authentication** | JWT (jsonwebtoken) with configurable expiry (default 1 day) |
| **Authorization** | `requireRole()` middleware factory — accepts variadic allowed roles |
| **Password Security** | bcrypt with 10 salt rounds, excluded from default query scope |
| **Token Rotation** | QR tokens rotate every 10s; old tokens invalidated before new ones created |
| **Input Validation** | Sequelize model validators + manual checks in controllers |
| **CORS** | Wide-open `cors()` — **needs tightening for production** |

### 4.3 QR Anti-Spoofing Flow

```mermaid
sequenceDiagram
    participant T as Teacher
    participant B as Backend
    participant S as Student

    T->>B: POST /session (classId, lecture, duration)
    B-->>T: sessionId + token + tokenExpiresAt

    loop Every 10 seconds
        T->>B: POST /session/:id/token
        B->>B: Invalidate all old tokens
        B-->>T: new token
        T->>T: Update QR code with new URL
    end

    S->>S: Scan QR code
    S->>B: POST /attendance (userId, sessionId, token, status)
    B->>B: Verify session active, token valid, not expired
    B->>B: Check duplicate (unique per user+session)
    B-->>S: 201 Attendance marked
```

> [!IMPORTANT]
> The rotating token mechanism is the core anti-cheating feature. Old screenshots of QR codes become invalid after 10 seconds.

---

## 5. Frontend — Page-by-Page Breakdown

### 5.1 Route Map

| Route | Component | Role | Description |
|---|---|---|---|
| `/` | Landing page | Public | Marketing page with Navbar, Hero, Features, HowItWorks, Preview, CTA, Footer |
| `/login` | LoginPage | Public | Email/password form with role-based redirect |
| `/register` | RegisterPage | Public | Registration with role selector (student/teacher) |
| `/teacher/dashboard` | TeacherDashboard | teacher/admin | Class grid with codes, copy button, create class CTA |
| `/teacher/create-class` | CreateClassPage | teacher/admin | Form for className, department, year, division |
| `/teacher/class/[classId]` | ClassDetailPage | teacher/admin | **Core page**: QR generation, live timer, results, attendance history table, at-risk students, session attendance modal |
| `/teacher/course/[courseId]` | CourseDetailPage | teacher/admin | Legacy/alternate route for class management |
| `/student/dashboard` | StudentDashboard | student | Class list with attendance %, pie chart, scan/join CTAs |
| `/student/scan` | ScanPage | student | Camera-based QR scanner using `@yudiel/react-qr-scanner` |
| `/student/join-class` | JoinClassPage | student | Class code input form |
| `/student/class/[classId]` | StudentClassDetail | student | Per-class attendance history view |

### 5.2 Key UI Components

| Component | File | Purpose |
|---|---|---|
| `AuthGuard` | [AuthGuard.tsx](file:///home/saad-dalvi/Projects/AMS-ag/frontend/app/components/AuthGuard.tsx) | Client-side route protection with role checking |
| `SessionAttendanceModal` | [SessionAttendanceModal.tsx](file:///home/saad-dalvi/Projects/AMS-ag/frontend/app/components/attendance/SessionAttendanceModal.tsx) | Slide-over modal for viewing/editing per-session attendance with toggle and bulk save |
| `Skeleton` | [Skeleton.tsx](file:///home/saad-dalvi/Projects/AMS-ag/frontend/app/components/Skeleton.tsx) | Loading placeholder component |
| `ToasterProvider` | [ToasterProvider.tsx](file:///home/saad-dalvi/Projects/AMS-ag/frontend/app/components/ToasterProvider.tsx) | react-hot-toast wrapper |
| `Navbar`, `Hero`, `Features`, `HowItWorks`, `Preview`, `CTA`, `Footer` | `components/` | Landing page sections |

### 5.3 API Client

[api.ts](file:///home/saad-dalvi/Projects/AMS-ag/frontend/app/lib/api.ts) — Axios instance with:
- Auto-attaches JWT from `localStorage` via request interceptor
- Auto-logout on 401 responses (clears storage, redirects to `/login`)
- Base URL hardcoded to `http://localhost:5000`

---

## 6. Data Flow — Complete Attendance Lifecycle

```mermaid
flowchart TD
    A[Teacher opens Class Detail page] --> B[Selects lecture + duration]
    B --> C[Clicks Generate QR Code]
    C --> D["Backend: POST /session"]
    D --> E[Session + first Token created]
    E --> F[QR displayed with session+token URL]

    F --> G{Every 10s}
    G --> H["Backend: POST /session/:id/token"]
    H --> I[Old tokens invalidated, new token created]
    I --> J[QR code updated on screen]
    J --> G

    F --> K[Student scans QR]
    K --> L["Student app: POST /attendance"]
    L --> M{Backend validates}
    M -->|Session active?| N{Token valid?}
    N -->|Yes| O{Already marked?}
    O -->|No| P[Attendance record created ✅]
    O -->|Yes| Q[409 Duplicate ❌]
    N -->|No| R[400 Invalid QR ❌]
    M -->|Expired| S[Session deactivated ❌]

    F --> T{Timer hits zero}
    T --> U["Backend: PUT /session/:id/end"]
    U --> V[Session deactivated]
    V --> W["Backend: GET /attendance/session/:id"]
    W --> X[Results displayed: present/absent lists]
```

---

## 7. Code Quality Assessment

### ✅ Strengths

| Area | Observation |
|---|---|
| **Consistent patterns** | All controllers follow the same `ok()`/`fail()` response helpers |
| **Model validation** | Comprehensive Sequelize validators with user-friendly messages |
| **Security layers** | JWT auth + role middleware + bcrypt + password scoping |
| **Anti-cheating** | Cryptographic token rotation + unique constraints prevent QR reuse |
| **UI polish** | Loading skeletons, empty states, error states, toast notifications — all handled |
| **Responsive design** | Mobile-first layouts with backdrop-blur headers, gradients, and animations |
| **N+1 prevention** | At-risk students uses batch `GROUP BY` query instead of per-student lookups |
| **Promise.allSettled** | Class detail page fetches 3 APIs in parallel with graceful partial failure |

### ⚠️ Areas for Improvement

#### Security Concerns

| Issue | Severity | Location | Detail |
|---|---|---|---|
| **Wide-open CORS** | 🔴 High | [app.js:11](file:///home/saad-dalvi/Projects/AMS-ag/backend/src/app.js#L11) | `app.use(cors())` allows any origin — should whitelist frontend domain |
| **Weak JWT secret** | 🔴 High | [.env:12](file:///home/saad-dalvi/Projects/AMS-ag/backend/.env#L12) | `your_super_secret_key` — must be a strong random value in production |
| **DB password in .env** | 🟡 Medium | [.env:7](file:///home/saad-dalvi/Projects/AMS-ag/backend/.env#L7) | Password `123456` — fine for dev, needs env-specific secrets management |
| **No rate limiting** | 🟡 Medium | [app.js](file:///home/saad-dalvi/Projects/AMS-ag/backend/src/app.js) | Login/register endpoints are unprotected against brute force |
| **Client-side auth only** | 🟡 Medium | [AuthGuard.tsx](file:///home/saad-dalvi/Projects/AMS-ag/frontend/app/components/AuthGuard.tsx) | AuthGuard checks localStorage — easily bypassed (backend still validates, but pages are visible) |

#### Architecture/Code Issues

| Issue | Severity | Location | Detail |
|---|---|---|---|
| **`sync({ alter: true })` in production** | 🔴 High | [app.js:64](file:///home/saad-dalvi/Projects/AMS-ag/backend/src/app.js#L64) | Can destroy data — use migrations instead |
| **N+1 in `getStudentSummary`** | 🟡 Medium | [attendance.controller.js:318-340](file:///home/saad-dalvi/Projects/AMS-ag/backend/src/controllers/attendance.controller.js#L318-L340) | Loops through classes and fires 2 queries each — should use batch aggregation |
| **Hardcoded API URL** | 🟡 Medium | [api.ts:4](file:///home/saad-dalvi/Projects/AMS-ag/frontend/app/lib/api.ts#L4) | `http://localhost:5000` — should use `NEXT_PUBLIC_API_URL` env var |
| **No test coverage** | 🟡 Medium | `tests/` | Only one test file (`qr-flow.test.js`), no test runner configured (`"test": "echo Error"`) |
| **Duplicate response helpers** | 🟢 Low | All controllers | `ok()`/`fail()` copied into every controller file — extract to shared utility |
| **Register always redirects to teacher** | 🟢 Low | [register/page.tsx:46](file:///home/saad-dalvi/Projects/AMS-ag/frontend/app/register/page.tsx#L46) | Students are redirected to `/teacher/dashboard` after registration |
| **Unused `late` status** | 🟢 Low | [attendance.model.js:63](file:///home/saad-dalvi/Projects/AMS-ag/backend/src/models/attendance.model.js#L63) | ENUM includes `late` but no logic handles it |

---

## 8. Dependency Analysis

### Backend Dependencies

| Package | Version | Purpose | Notes |
|---|---|---|---|
| express | 5.2.1 | HTTP framework | ⚠️ Express 5 is in pre-release — may have breaking changes |
| sequelize | 6.37.8 | ORM | Stable, well-tested |
| pg / pg-hstore | 8.20.0 | PostgreSQL driver | Standard choice |
| bcrypt | 6.0.0 | Password hashing | Native module — needs build tools |
| jsonwebtoken | 9.0.3 | JWT auth | Standard |
| cors | 2.8.6 | CORS middleware | Needs configuration |
| dotenv | 17.3.1 | Env loading | Standard |
| nodemon | 3.1.14 | Dev auto-restart | Dev only |

### Frontend Dependencies

| Package | Version | Purpose | Notes |
|---|---|---|---|
| next | 16.1.7 | React framework | Latest major version |
| react / react-dom | 19.2.3 | UI library | React 19 with new features |
| axios | 1.13.6 | HTTP client | Well-configured with interceptors |
| @yudiel/react-qr-scanner | 2.5.1 | QR scanning | Camera-based, dynamically imported to avoid SSR |
| qrcode.react | 4.2.0 | QR generation | SVG-based, used for displaying attendance QR |
| recharts | 3.8.0 | Charts | Used for pie chart on student dashboard |
| lucide-react | 0.577.0 | Icons | Consistent icon library throughout |
| react-hot-toast | 2.6.0 | Notifications | Global toast provider |
| tailwindcss | 4 | Styling | v4 with PostCSS integration |

---

## 9. File Structure Summary

```
AMS-ag/
├── backend/
│   ├── .env                          # DB + JWT config
│   ├── package.json                  # Express 5 + Sequelize
│   ├── src/
│   │   ├── app.js                    # Entry point, middleware, routes, server startup
│   │   ├── config/
│   │   │   └── database.js           # Sequelize instance + connection test
│   │   ├── controllers/
│   │   │   ├── auth.controller.js    # register, login
│   │   │   ├── attendance.controller.js  # 9 handlers (mark, get, update, delete, bulk)
│   │   │   ├── class.controller.js   # CRUD + join + at-risk analytics
│   │   │   ├── session.controller.js # create, rotate, end, history
│   │   │   └── user.controller.js    # CRUD (admin)
│   │   ├── middleware/
│   │   │   ├── auth.middleware.js     # JWT verification
│   │   │   └── role.middleware.js     # Role-based access control
│   │   ├── models/
│   │   │   ├── index.js              # Model init + associations
│   │   │   ├── user.model.js         # User with bcrypt hooks
│   │   │   ├── class.model.js        # Class entity
│   │   │   ├── session.model.js      # Timed attendance session
│   │   │   ├── sessionToken.model.js # Rotating QR tokens
│   │   │   ├── attendance.model.js   # Attendance records
│   │   │   └── studentClass.model.js # Many-to-many join table
│   │   ├── routes/
│   │   │   ├── auth.routes.js
│   │   │   ├── attendance.routes.js
│   │   │   ├── class.routes.js
│   │   │   ├── session.routes.js
│   │   │   ├── student.routes.js
│   │   │   └── user.routes.js
│   │   └── utils/
│   │       └── jwt.js                # Token generation + verification
│   └── tests/
│       └── qr-flow.test.js           # QR flow integration test
│
├── frontend/
│   ├── package.json                  # Next.js 16 + React 19
│   ├── app/
│   │   ├── layout.tsx                # Root layout with Inter font + Toaster
│   │   ├── page.tsx                  # Landing page (public)
│   │   ├── globals.css               # Tailwind base styles
│   │   ├── lib/
│   │   │   └── api.ts                # Axios client with JWT interceptors
│   │   ├── components/
│   │   │   ├── AuthGuard.tsx         # Client-side route protection
│   │   │   ├── Skeleton.tsx          # Loading placeholder
│   │   │   ├── ToasterProvider.tsx   # Toast notifications
│   │   │   ├── Navbar.tsx, Hero.tsx, Features.tsx, etc.  # Landing page sections
│   │   │   └── attendance/
│   │   │       └── SessionAttendanceModal.tsx  # Edit session attendance modal
│   │   ├── login/page.tsx            # Login form
│   │   ├── register/page.tsx         # Register form with role selection
│   │   ├── teacher/
│   │   │   ├── dashboard/page.tsx    # Class grid
│   │   │   ├── create-class/page.tsx # Create class form
│   │   │   ├── class/[classId]/page.tsx   # QR + analytics (925 lines)
│   │   │   └── course/[courseId]/page.tsx  # Legacy course detail
│   │   └── student/
│   │       ├── dashboard/page.tsx    # Classes + pie chart + stats
│   │       ├── scan/page.tsx         # QR camera scanner
│   │       ├── join-class/page.tsx   # Join via code
│   │       └── class/[classId]/page.tsx   # Class attendance detail
│   └── certificates/                 # HTTPS certs for local dev
│
└── README.md
```

---

## 10. Recommended Improvements

### 🔴 Critical (Pre-Production)

1. **Replace `sync({ alter: true })` with Sequelize migrations** — Current setup will destructively modify tables in production
2. **Configure CORS properly** — Whitelist only the frontend origin
3. **Use strong JWT secret** — Generate a 256-bit random key, load from environment
4. **Add rate limiting** — Use `express-rate-limit` on auth endpoints
5. **Fix register redirect** — Students should go to `/student/dashboard`, not `/teacher/dashboard`

### 🟡 Important (Quality)

6. **Use environment variables for API URL** — Replace hardcoded `localhost:5000` with `NEXT_PUBLIC_API_URL`
7. **Fix N+1 in `getStudentSummary`** — Replace the loop with a single aggregation query
8. **Extract shared response helpers** — Move `ok()`/`fail()` to a utility file
9. **Add proper test infrastructure** — Configure Jest/Vitest, add unit and integration tests
10. **Add server-side auth for Next.js** — Use Next.js middleware for route protection instead of client-only `AuthGuard`

### 🟢 Nice-to-Have

11. **Add request validation middleware** — Use `express-validator` or `zod` for input validation
12. **Implement refresh tokens** — Current JWT expires in 1 day with no refresh mechanism
13. **Add pagination to session history** — Currently loads all sessions at once
14. **Implement the `late` attendance status** — Either use it or remove from the enum
15. **Add an admin dashboard** — Admin role exists but has no dedicated UI
16. **Add WebSocket for real-time updates** — Teachers could see attendance count update live during a session

---

## 11. Summary

AttendEase is a **well-structured, feature-complete attendance system** with a thoughtful anti-cheating mechanism (rotating QR tokens) and clean separation of concerns. The codebase follows consistent patterns across both frontend and backend, with good attention to UX details (loading states, error handling, responsive design).

The primary areas requiring attention before any production deployment are **security hardening** (CORS, JWT secret, rate limiting) and **database migration strategy** (replacing `sync({ alter: true })`). The frontend could benefit from server-side authentication middleware and environment-based API configuration.
