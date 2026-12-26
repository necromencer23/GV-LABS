# Guided Virtual Cyber Labs

A browser-based cybersecurity lab platform for teaching **Network Security**, **Ethical Hacking**, **Pentesting**, and **Forensics** — from Basic to Advanced — with real isolated KVM virtual machines, Open vSwitch port mirroring, `tshark` packet capture, Apache Guacamole desktops, and role-enforced Teacher & Student portals.

> For a full architectural walkthrough, progress summary, and teammate onboarding guide, see **[TEAM_HANDOFF.md](./TEAM_HANDOFF.md)**.
> The source-of-truth specification lives in **[AGENTS.md](./AGENTS.md)**.

## Key Features Built

### Authentication & Role Enforcement
- Separate **Student Portal** (teal) and **Instructor Control Center** (navy) with server-enforced `teacher` and `student` roles.
- No public signup. Passwords hashed with **Argon2id**, PostgreSQL-backed failed-login rate limiting, exact same-origin / allowlist CSRF & WebSocket Origin protection, and mandatory `Secure` cookies + HSTS + default-password startup refusal in `production`.
- Students can change their own password inside **Account → Change Password** (`POST /api/auth/change-password`).

### Teacher Features
- **Control Center:** Live KPI strip (active students, published/draft lessons, VM base images ready, active sandboxes), student directory, and quick tools.
- **Lessons & Syllabus Authoring:** Versioned lessons (`draft` → `published`; edits create a new version without altering running students), markdown reading material, ordered steps (`typed_answer` or `packet_match`), structured **4-type detection rule form** (no raw JSON), and drag-and-drop lesson topology builder with explicit **Host / Attacker / Target** role selection.
- **Lab Sandbox:** Build and test real isolated networks of Kali, Ubuntu, Windows (when images are supplied), Metasploitable 2 (when supplied), OVS switches, and Ubuntu + FRR routers.
- **Students & Access:** Create, search, deactivate/reactivate, reset passwords for, and delete student accounts.

### Student Learner Features
- **My Progress Dashboard:** Real computed completion totals, steps completed, saved bookmarks, notes count, practice labs count, domain-by-domain progress bars, **Recent Lessons** resume list, and **Recommended Next Lesson** card.
- **Syllabus & Lessons:** Search by keyword, filter by **Domain**, **Level**, and **Status** (`Bookmarked`, `In progress`, `Completed`, `Not started`), and bookmark lessons.
- **3-Column Guided Lab Workspace:**
  - Left **`Lab Plan`** sequential step checklist with live progress bar and elapsed timer.
  - Center **Locked Lab Network** (real VMs, multi-tab serial consoles, Guacamole VNC desktop, live packet animation, 5-stage timeline, replay slider, PCAP download), **Reading Guide**, and **Command Cheatsheet & Protocol Glossary** (one-click copy commands, common ports, TCP flags, OSI terms).
  - Right **Step Verification** (`typed_answer` or `packet_match` checked strictly after step unlock) + private persisted **`My Lab Notes`** scratchpad + **Lesson Capture Rules**.
- **Practice Tab:** Isolated sandbox where students build, cable, power on, and inspect their own networks without affecting any lesson.
- **Multi-Tab Terminal UX:** Keep multiple VM terminals open side by side as tabs, copy IP / login credentials in one click, clear screen, expand height, and auto-detect stopped VMs with inline **Start** recovery.

## Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4, React Flow (`@xyflow/react` v12), xterm.js, `guacamole-common-js`, Lucide icons |
| Backend | Python 3.12, FastAPI, SQLAlchemy 2, Alembic, Pydantic v2, Argon2id (`argon2-cffi`), Paramiko (SSH), WebSockets |
| Database | PostgreSQL |
| Virtualization & Networking | KVM/QEMU + `libvirt`, Open vSwitch (`br-<short>` with port mirroring), Ubuntu + FRR router VM template |
| Desktop & Packet Capture | Apache `guacd` 1.6.0 (localhost VNC proxy, no RDP), `tshark` (PCAP + `-V` layers + `-x` hex bytes) |

## Quick Start (Windows 11 + WSL2 Ubuntu Demo)

### Prerequisites
- Python 3.12, Node.js LTS, PostgreSQL, Git (installed outside OneDrive — this repo lives at `C:\dev\labs`).
- Ubuntu in WSL2 with KVM (`/dev/kvm`), `libvirtd`, `openvswitch-switch`, `guacd`, and `tshark` configured.
- VM base images placed in `/var/lib/cyberlabs/images` on the lab server (see missing images below).

### 1. Backend
```powershell
cd C:\dev\labs\backend
copy .env.example .env   # set DATABASE_URL, TEST_DATABASE_URL, SSH settings, and seed passwords
.\.venv\Scripts\alembic.exe upgrade head
.\.venv\Scripts\python.exe -m app.seed
.\.venv\Scripts\uvicorn.exe app.main:app --host 127.0.0.1 --port 8000
```

> Keep WSL2 alive during lab sessions in another terminal so VMs don't auto-shutdown after ~8s idle:
> ```powershell
> wsl -d Ubuntu -u ubuntu -- exec sleep infinity
> ```

### 2. Frontend
FastAPI serves the built SPA (`frontend/dist`) directly at **`http://127.0.0.1:8000`**.
To rebuild after frontend edits or run the Vite dev server with hot reload:
```powershell
cd C:\dev\labs\frontend
npm install
npm run build     # updates frontend/dist served by FastAPI on :8000
npm run dev       # optional Vite dev server on http://127.0.0.1:5173
```

### 3. Default Seeded Accounts (Local Dev Only)
- Teacher: `SEED_TEACHER_EMAIL` (default `teacher@cyberlabs.local`), password from `SEED_TEACHER_PASSWORD` in `backend/.env`.
- Students: `student1@cyberlabs.local` … `student5@cyberlabs.local`, password from `SEED_STUDENT_PASSWORD` in `backend/.env`.
- Guest VM logins (inside lab terminals): Kali (`kali / kali`), Ubuntu & FRR Router (`lab / cyberlab`).

## Tests & Lint
```powershell
cd C:\dev\labs\backend
.\.venv\Scripts\ruff.exe check app tests
.\.venv\Scripts\pytest.exe -q
```
```powershell
cd C:\dev\labs\frontend
npm run build
```

## Current VM Base Images (`/var/lib/cyberlabs/images`)
| Image File | Status | Notes |
|---|---|---|
| `noble-server-cloudimg-amd64.img` | Ready | Ubuntu Server target VM |
| `kali-linux-2026.4-qemu-amd64.qcow2` | Ready | Kali Linux desktop + CLI VM |
| `ubuntu-frr-router.qcow2` | Ready | Ubuntu + FRR (`vtysh`) router VM |
| `windows-7.qcow2` | **Missing** | Supply externally to finish M3/M4 |
| `windows-10.qcow2` | **Missing** | Supply externally to finish M3/M4 |
| `metasploitable-2.qcow2` | **Missing** | Supply externally to finish M3 |

## Production HTTPS & Pre-Launch Checklist
Before any student uses a shared Linux server:
1. Terminate TLS on `443` via Caddy (`deploy/Caddyfile.example`) or Nginx, forwarding `X-Forwarded-For` and `X-Forwarded-Proto` plus WebSocket `Upgrade`/`Connection`.
2. Keep PostgreSQL (`5432`), `uvicorn` (`8000`), `guacd` (`4822`), and QEMU VNC (`5900+`) bound to `127.0.0.1` only.
3. Set `APP_ENV=production`, `ALLOWED_ORIGINS=https://<your-hostname>`, `TRUST_PROXY_HEADERS=true`, and strong DB credentials.
4. Rotate every seeded password (via **Account → Change Password** or instructor reset) and remove `SEED_TEACHER_PASSWORD` / `SEED_STUDENT_PASSWORD` from `backend/.env`. Production startup refuses to boot while any default/seed password remains active.
5. Never attach any lab OVS bridge (`br-*`) to a physical network interface or assign it a host IP.
