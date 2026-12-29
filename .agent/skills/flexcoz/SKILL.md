---
name: flexcoz
description: Project-specific context for Flexcoz — a 3-layer construction cost management system with Laravel 5.8 auth/app APIs and Next.js 16 frontend. Use this skill for any task related to Flexcoz project development, deployment, or maintenance.
---

# Flexcoz Project Skill

This skill provides the complete context for the Flexcoz project. Always reference the following files in `.agent/` before starting any task:

## Required Reading Order

1. **`.agent/project-profile.md`** — Full project analysis: architecture, databases, endpoints, tech stack, connections between authapi/appapi/appnextjs
2. **`.agent/deployment.md`** — Development (Windows 11 + Laragon) and production (Rumahweb cPanel) deployment context
3. **`.agent/conventions.md`** — Code conventions, patterns, repository structure, naming, and standards for all three layers

## Quick Reference

### Project Structure
```
flexcozspa/
├── authapi/        # Laravel 5.8 — JWT Auth SSO
├── appapi/         # Laravel 5.8 — Business CRUD API
├── appnextjs/      # Next.js 16 — PWA Frontend
├── directives/     # SOPs (Layer 1)
├── execution/      # Python scripts (Layer 3)
├── .agent/         # Agent guidance & context
└── AGENTS.md       # Mirrored agent instructions
```

### Key Architecture
- **authapi** issues JWT tokens (1yr TTL, HS256) with custom claims: `username`, `roles`, `bo`, `prv`
- **appapi** provides REST CRUD for projects, contracts (with budget sheets), orders (with actual sheets), expenses
- **appnextjs** consumes both via Axios with shared JWT token, Zustand for client state, React Query for server state
- Both Laravel APIs share the same `Arins\` internal package (repository pattern, service layer, custom middleware)

### Dev vs Prod
| | Dev | Prod |
|---|---|---|
| Host | Windows 11 + Laragon | Rumahweb cPanel |
| authapi URL | http://authapi.localhost/ | https://authapi.hd-desk.com/ |
| appapi URL | http://appapi.localhost/ | https://dnbcostapi.hd-desk.com/ |
| Frontend | http://localhost:3000 | Static export or Node server |

## Self-Annealing Note
If you encounter errors or learn new constraints during work, update the relevant `.agent/*.md` file to capture the learning.
