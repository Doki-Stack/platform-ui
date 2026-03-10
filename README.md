# platform-ui

Platform UI for the Doki Stack platform. A Next.js 14+ application providing task management, plan review, HITL approval, and real-time log streaming.

## Purpose

The Platform UI is the primary interface for platform engineers to interact with the Doki Stack system. Users create tasks in natural language, review generated plans with diff views, approve or reject changes, and monitor execution in real-time via SSE streaming.

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Framework | Next.js 14+ (App Router) |
| Language | TypeScript |
| UI Components | Radix UI |
| Styling | Tailwind CSS |
| Data Fetching | TanStack Query |
| Auth | next-auth + Auth0 (OIDC) |
| Real-time | @microsoft/fetch-event-source (SSE) |
| Types | @doki-stack/shared |

## Pages

| Page | Description |
|------|-------------|
| `/login` | Auth0 SSO login |
| `/tasks` | Task list with filters and search |
| `/tasks/new` | New task creation (chat + form) |
| `/tasks/:id` | Task detail with plan review and diff viewer |
| `/tasks/:id/approve` | Approval interface |
| `/tasks/:id/logs` | Real-time SSE log streaming |
| `/audit` | Audit log viewer |
| `/settings` | User and org settings |

## RBAC

| Role | Capabilities |
|------|-------------|
| Viewer | View tasks, plans, logs |
| Operator | Create tasks |
| Approver | Approve/reject plans |
| Admin | All + settings management |

## Implementation Phase

**Phase 1** (Weeks 7-16) — Scaffold with auth in Phase 1, full features in Phase 2.

## License

Apache License 2.0 — see [LICENSE](LICENSE)
