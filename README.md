# TaskFlow

**A collaborative project and task management application with role-scoped access and live updates.**

TaskFlow helps teams organize projects, assign work, track task lifecycles, and keep dashboards synchronized. It is implemented as a Next.js application with Prisma-backed PostgreSQL persistence and Pusher-based realtime events.

**Live application:** https://task-manager-ten-lac-95.vercel.app  
**Repository:** https://github.com/Shivraj098/task-manager

## Capabilities

- Credential-based authentication and session handling.
- Project creation and project membership management.
- Role-aware access for project administrators and members.
- Task creation, assignment, priorities, due dates, and lifecycle transitions.
- Personalized dashboards and task-status summaries.
- Realtime project and task updates through Pusher.
- Server-side validation and centralized service logic.
- Automated tests configured with Vitest and Playwright.

## Architecture

TaskFlow uses the Next.js App Router for the application UI and server-side route handlers. The repository separates UI, shared libraries/providers, server-side business logic, and database access.

```mermaid
flowchart TD
  U[Browser] --> UI[Next.js App Router]
  UI --> AUTH[NextAuth session]
  UI --> API[Route handlers]
  API --> VALIDATE[Zod validation]
  VALIDATE --> SERVICE[Server-side services]
  SERVICE --> ORM[Prisma]
  ORM --> DB[(PostgreSQL)]
  SERVICE --> PUSH[Pusher event publication]
  PUSH --> CLIENTS[Subscribed team clients]
```

## Data model

The Prisma schema models users, projects, project memberships, and tasks. Memberships use a composite key across user and project, while tasks reference their project and optional assignee. Task status and priority are represented as enums.

## Engineering considerations

- **Project-scoped membership.** Membership is explicit and can be used as an authorization boundary for project and task operations.
- **Centralized server logic.** The source tree separates server-side logic from App Router presentation and request handlers.
- **Realtime as notification, not persistence.** PostgreSQL remains the data store; Pusher distributes updates to connected clients.
- **Task lifecycle.** Status values are constrained to pending, in-progress, and done states.

## Technology

| Area | Technologies |
|---|---|
| Application | Next.js 16, React 19, TypeScript |
| Data | PostgreSQL, Prisma 7 |
| Authentication | NextAuth |
| Validation | Zod |
| Realtime | Pusher Channels |
| Testing | Vitest, Testing Library, Playwright |
| Deployment | Vercel |

## Getting started

### Requirements

- Node.js compatible with the Next.js version in `package.json`
- npm
- PostgreSQL

### Install

```bash
git clone https://github.com/Shivraj098/task-manager.git
cd task-manager
npm ci
```

Configure the environment variables expected by the application and Prisma. The repository does not include a root `.env.example` in the current tree, so inspect the environment validation/configuration in `src/server` before setting local values. Generate the Prisma client and apply the migrations using the commands supported by the installed Prisma version:

```bash
npx prisma generate
npx prisma migrate deploy
npm run dev
```

### Quality checks

```bash
npm run lint
npm test
npm run test:e2e
npm run build
```

The root scripts currently expose lint, Vitest, Playwright, and Next.js build commands. A dedicated root typecheck script is not defined in the current `package.json`.

## Repository layout

```text
prisma/          Prisma schema and migrations
src/app/         Next.js routes and route handlers
src/components/  Shared UI components
src/hooks/       Client hooks
src/lib/         Shared application utilities
src/providers/   Application providers
src/server/      Server-side business logic
src/tests/       Test support and test suites
```

## Deployment

The repository lists https://task-manager-ten-lac-95.vercel.app as the deployed application. Configure the production database, authentication secrets, and Pusher credentials in the hosting environment before validating realtime workflows.

## Verification note

The README documents the test tooling configured in the repository. This review did not execute the suite or verify current production behavior.

## License

No explicit license file is present in the repository.
