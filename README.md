# Haq Ka Paisa (हक का पैसा)

**Mission:** Help every Indian resident discover government benefits they may qualify for, understand requirements in their own language, prepare documents, apply through official portals, and track their progress.

> **Important Notice:** Haq Ka Paisa is an independent assistance platform. Final eligibility, approval, and benefit release are decided by the relevant government department. All seeded sample schemes in this demo are marked `DEMO DATA — NOT VERIFIED`.

---

## Architecture & Surfaces

- **Citizen App (`apps/citizen-web`, port `3000`):** Mobile-first Next.js PWA with Hindi, Marathi, English, Bengali, Tamil, Telugu, Kannada + extensible language registry, Easy Mode, audio read-out, deterministic eligibility interview, secure document locker, assisted service-centre mode (`/assisted`), and simulated portal (`/demo-portal/[slug]`).
- **Admin & Verification Portal (`apps/admin-web`, port `3001`):** RBAC-protected governance console for source monitoring, candidate discovery inbox, approval/publish workflow, audit logs, and Google integrations health.
- **FastAPI Backend (`apps/api`, port `8000`):** REST API under `/api/v1`, SQLAlchemy 2, Alembic, deterministic eligibility engine, local private document vault, and feature-gated Google integration adapters (`apps/api/integrations/google/`).
- **Chrome / Edge Extension (`apps/browser-extension`):** Manifest V3 Side Panel assistant with domain allowlist, foreground user-initiated voice controls, and strict sensitive-field exclusion.

---

## Quick Start on Windows 10/11 (Zero-Docker `MOCK_MODE=true`)

1. **Setup:**
   ```powershell
   .\scripts\setup-windows.ps1
   ```
2. **Start all services (API + Citizen App + Admin Portal):**
   ```powershell
   .\scripts\dev.ps1
   ```
3. **Run all automated tests:**
   ```powershell
   .\scripts\test.ps1
   ```

### Manual Terminal Commands (Windows / macOS / Linux)

```bash
cp .env.example .env
# Backend
cd apps/api
python -m venv .venv
# Windows: .\.venv\Scripts\uvicorn.exe app.main:app --reload --port 8000
# macOS/Linux: ./.venv/bin/uvicorn app.main:app --reload --port 8000

# Frontend (in separate terminals)
pnpm --filter @haq-ka-paisa/citizen-web dev
pnpm --filter @haq-ka-paisa/admin-web dev
pnpm --filter @haq-ka-paisa/browser-extension build
```

### Docker Compose (PostgreSQL + Redis + Full Stack)

```bash
docker compose up --build
```

---

## Local URLs & Demo Credentials (Local Development Only)

- **Citizen App:** `http://localhost:3000`
- **Admin Portal:** `http://localhost:3001`
- **FastAPI Swagger Docs:** `http://localhost:8000/docs`
- **Simulated Official Portal:** `http://localhost:3000/demo-portal/demo-pm-kisan-sample`

| Role | Email | Password | Phone / Demo OTP |
|---|---|---|---|
| Citizen (Demo Farmer) | `citizen@haqkapaisa.demo` | `Demo1234!` | `9876543210` / `123456` |
| Super Admin | `admin@haqkapaisa.demo` | `Demo1234!` | — |
| Scheme Verifier | `verifier@haqkapaisa.demo` | `Demo1234!` | — |
| Publisher | `publisher@haqkapaisa.demo` | `Demo1234!` | — |
| CSC Operator | `operator@haqkapaisa.demo` | `Demo1234!` | — |

---

## Documentation Index

- [Implementation Plan](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/IMPLEMENTATION_PLAN.md)
- [Design System](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/design-system.md)
- [User Flows](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/user-flows.md)
- [Screen Inventory](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/screen-inventory.md)
- [Accessibility Checklist](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/accessibility-checklist.md)
- [System Architecture](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/architecture.md)
- [Google Integrations](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/google-integrations.md) & [Google Cloud Setup](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/google-cloud-setup.md)
- [Extension Permissions](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/extension-permissions.md) & [Extension Install](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/extension-install.md)
- [Threat Model](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/threat-model.md)
- [Demo Script](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/docs/demo-script.md)
- [Validation Report](file:///c:/Users/sande/OneDrive/Desktop/HaqSetu_/VALIDATION.md)

# HaqSetu_

# HaqSetu_
