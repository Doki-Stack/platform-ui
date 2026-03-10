# platform-ui — High-Level Design

## Overview

The Platform UI is a Next.js 14+ application using the App Router. It communicates exclusively with the `api-server` (never directly with MCP servers or agents). Auth is handled via next-auth with Auth0.

## Architecture

```
platform-ui/
├── src/
│   ├── app/                   # Next.js App Router
│   │   ├── layout.tsx         # Root layout with providers
│   │   ├── page.tsx           # Home → redirect to /tasks
│   │   ├── login/
│   │   ├── tasks/
│   │   │   ├── page.tsx       # Task list
│   │   │   ├── new/
│   │   │   └── [id]/
│   │   │       ├── page.tsx   # Task detail + plan review
│   │   │       ├── approve/
│   │   │       └── logs/
│   │   ├── audit/
│   │   └── settings/
│   ├── components/            # Reusable UI components
│   │   ├── ui/                # Radix UI primitives
│   │   ├── task/
│   │   ├── plan/
│   │   └── layout/
│   ├── lib/                   # Utilities
│   │   ├── api.ts             # API client (TanStack Query)
│   │   ├── auth.ts            # next-auth config
│   │   └── sse.ts             # SSE client
│   └── styles/
├── public/
├── next.config.js
├── tailwind.config.ts
├── package.json
└── Dockerfile
```

## EE Extension Points

The UI supports dynamic loading of EE components when an EE license is present:
- EE components are published as `@doki-stack/ee-ui` (npm)
- UI checks license status on load
- If EE is licensed, dynamically imports EE pages and components

## Dependencies

| Dependency | Type |
|-----------|------|
| `@doki-stack/shared` | TypeScript types (npm) |
| `api-server` | HTTP API (runtime) |
| Auth0 | Identity provider (runtime) |
