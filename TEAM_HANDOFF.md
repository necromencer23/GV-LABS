# Guided Virtual Cyber Labs — Team Handoff & Completion Guide

**Last Updated:** 2026-12-24
**Repo Location:** `C:\dev\labs` (moved out of OneDrive so file locking/sync never corrupts builds or DBs)
**Source of Truth:** [`AGENTS.md`](./AGENTS.md)
**Git Branch:** `main`

This document lets any teammate read one file and immediately understand:
1. What this project is and what **is already built & verified**.
2. How the architecture, VMs, networking, packet capture, and database work.
3. How to start, rebuild, test, and troubleshoot locally.
4. **Exactly what remains until the MVP is 100% done** (and what comes after in Post-MVP items `#7–#11`).

---

## 1. Project Snapshot & Status

### MVP Requirements (`AGENTS.md`)

| Req | Summary | Status | Notes |
|---|---|---|---|
| **R1** | Real browser terminal + GUI desktop, Packet Tracer-style topology, live packet animation, attacker/target highlight, 5-stage timeline, layer/byte inspector, replay slider, PCAP download | **PASS (Linux)** / Pending Windows image | Kali, Ubuntu, and FRR router terminals + Kali Guacamole VNC + `nmap`/ping capture + layers/hex + replay + PCAP verified live. Windows desktop awaits `windows-7.qcow2` / `windows-10.qcow2`. |
| **R2** | One backend inventory drives both topology canvas and Machines panel; changes sync across tabs without reload | **PASS** | FastAPI broadcasts `lab.updated` over `/ws/labs/{lab_id}` on every REST mutation; verified across two simultaneous sockets. |
| **R3** | Separate teacher & student logins, syllabus authoring, versioned publishing, ordered sequential steps, locked lesson labs, isolated Practice tab | **PASS (local dev)** | Enforced on server (`403` on teacher routes for students; `403` on mutating locked lesson labs; v1 students stay pinned when v2 publishes). |
| **R4** | Adding a laptop asks OS from dropdown (`Windows 7`, `Windows 10`, `Kali`, `Ubuntu`, `Metasploitable 2`) and boots a real VM | **PARTIAL (external images needed)** | Dropdown & honest availability API work. `kali`, `ubuntu`, and `frr_router` boot for real. Missing `windows-7.qcow2`, `windows-10.qcow2`, and `metasploitable-2.qcow2` return honest `503` instead of faking VMs. |
| **R5** | Every lesson has a Domain (`Network Security`, `Ethical Hacking`, `Pentesting`, `Forensics`) and Level (`Basic`, `Intermediate`, `Advanced`); students browse by both | **PASS** | Plus search, status filter (`Bookmarked`, `In progress`, `Completed`, `Not started`), bookmarks, notes, progress dashboard, cheatsheet, and password change. |

### Milestones (`0`–`6`)

| # | Milestone | Status | Evidence / Remaining Blocker |
|---|---|---|---|
| **0** | Proof of hard parts (isolated Kali/Ubuntu, browser console, real ping PCAP) | **DONE** | Proven on WSL2 Ubuntu KVM/OVS. Old `Milestone 0 Proof` UI/API was later removed so the app ships as a final product (`/api/teacher/m0/status` → `404`). |
| **1** | Logins and server-enforced roles | **DONE** | `student1` refused `25/25` `/api/teacher/*` routes (`403`), cross-student `403`, rate limiting, Argon2id, CSRF/Origin checks. |
| **2** | Synced topology & Machines panel | **DONE** | Two-tab real-time WebSocket sync verified for add/rename/OS/role/link/unlink/delete. |
| **3** | Real VMs from dropdown (all 5 OSes) | **BLOCKED (3 images)** | Kali, Ubuntu, and FRR router boot & ping (`0% packet loss`). **To finish M3:** supply `windows-7.qcow2`, `windows-10.qcow2`, and `metasploitable-2.qcow2` in `/var/lib/cyberlabs/images` and boot-test each. |
| **4** | Browser terminal & desktop | **DONE (Linux) / PENDING (Win)** | Kali/Ubuntu/FRR serial console WS verified (`vtysh` works on router); Kali Guacamole VNC WS returns `ready`. **To finish M4:** open a real Windows desktop via Guacamole once Windows images are supplied. |
| **5** | Capture, animation, timeline, replay, PCAP | **DONE** | Live `ping` + `nmap -Pn -sT -p 20-35` captured 38 packets; `layers` + `hex_dump` returned; timeline lit `recon` & `scanning` (other 3 dimmed); valid PCAP (`4d3cb2a1`). Real cable unplug/replug toggles `virsh domif-setlink`. |
| **6** | Lessons, locking, Practice, pre-launch HTTPS | **DONE (dev) / PENDING (prod deploy)** | Versioned publishing, 4 structured rule types, typed + `packet_match` (post-unlock cutoff) checks, Practice isolation pass. **To finish M6 for students:** deploy over HTTPS (`deploy/Caddyfile.example`) with `APP_ENV=production` and rotate all default passwords. |

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Browser["Browser (React + TS + Tailwind v4 + React Flow + xterm.js + Guacamole JS)"]
    FastAPI["FastAPI Backend (127.0.0.1:8000)\nREST + SPA static + WebSockets"]
    PG[("PostgreSQL (127.0.0.1:5432)\nUsers, Labs, Lessons, Notes, Bookmarks")]
    WSL["Linux Lab Server (WSL2 Ubuntu now; Cloud Linux later)\nSSH 127.0.0.1:2222"]
    Guacd["guacd 1.6.0\n127.0.0.1:4822"]
    Libvirt["KVM/QEMU + libvirt\nCoW qcow2 Overlays"]
    OVS["Isolated OVS Bridge (br-<short>)\nNO host IP · NO physical NIC · Mirror port"]
    Tshark["tshark\nPCAP + -V layers + -x hex"]

    Browser -- "HTTP/REST + Cookie + CSRF" --> FastAPI
    Browser -- "WS: live sync, console, Guacamole" --> FastAPI
    FastAPI --> PG
    FastAPI -- "SSH (Paramiko)" --> WSL
    FastAPI -- "VNC Proxy" --> Guacd
    Guacd -- "127.0.0.1:5900+" --> Libvirt
    WSL --> Libvirt
    WSL --> Tshark
    Libvirt --> OVS
    OVS -. "Mirror copy" .-> Tshark
```

### Key Design Decisions
- **Cloud-ready config:** Lab server host, SSH port/user/key, image dir (`/var/lib/cyberlabs/images`), runtime dir (`/var/lib/cyberlabs/runtime`), captures dir (`/var/lib/cyberlabs/captures`), and `guacd` host/port are all environment variables in `backend/.env` so moving from WSL2 to a cloud Linux server needs config changes only.
- **Explicit roles (fixed!):** Every VM node has a DB-backed `node_role` (`host` | `attacker` | `target`). Packet animations (`TX →` / `← RX` + moving teal orb) are driven by captured packets, **never** by guessing that the router's broadcast traffic is an attacker.
- **Single-origin serving:** FastAPI serves `frontend/dist` at `http://127.0.0.1:8000`, so teammates don't even need Vite running unless actively developing frontend components.
- **Origin & CSRF safety:** `is_origin_allowed()` allows configured `ALLOWED_ORIGINS` plus exact same-origin requests (case-insensitive, respecting `X-Forwarded-Proto` only when `TRUST_PROXY_HEADERS=true`) and refuses cross-origin spoofing (`403` / WS `4403`).
- **Auto-syncing real VM state:** Console & desktop WebSockets verify real `virsh domstate` before connecting and broadcast `runtime.synced` if a VM stopped (e.g., after WSL2 idled). Opening a lab in the UI also runs one silent background sync so stale `RUNNING` badges never lie.
- **Forced light canvas for React Flow v12:** `className="light"` + `bgColor="#f8fafc"` on `<Background>` + `.react-flow { color-scheme: light !important; }` prevents Windows/browser OS dark mode from turning the topology background black.
- **No grade reports, no faked state:** Per `AGENTS.md`, missing images return `503`, empty stages stay dimmed, and grade reports are intentionally excluded.

---

## 3. Repository Structure

```text
C:\dev\labs\
├── AGENTS.md                         # Source-of-truth MVP spec & rules
├── README.md                         # Setup & quick-start guide
├── TEAM_HANDOFF.md                   # This file
├── deploy/
│   └── Caddyfile.example             # Production HTTPS reverse proxy template
├── scripts/
│   ├── cyberlabs-prep-kali.sh        # Root helper installed to /usr/local/bin/cyberlabs-prep-kali
│   ├── m3_m6_verify.py               # Runtime verification script
│   └── verify_final.py               # End-to-end Kali/Ubuntu/FRR ping & capture check
├── backend/
│   ├── .env.example                  # Copy to .env (never commit .env!)
│   ├── alembic/versions/
│   │   ├── 0001_initial_auth.py
│   │   ├── 0002_labs_topology.py
│   │   ├── 0003_lessons_versioning.py
│   │   ├── 0004_security_hardening.py
│   │   ├── 0005_vm_runtime.py
│   │   ├── 0006_detection_and_packet_checks.py
│   │   ├── 0007_device_roles.py
│   │   ├── 0008_student_learner_features.py
│   │   ├── 0009_student_skill_stats.py
│   │   └── 0010_devices_services_config.py
│   ├── app/
│   │   ├── main.py                   # FastAPI app + SPA static serving
│   │   ├── config.py                 # Env settings
│   │   ├── db.py / models.py / schemas.py
│   │   ├── dependencies.py           # Auth, RBAC, is_origin_allowed, verify_csrf
│   │   ├── hardening.py              # Login rate limiting & production guards
│   │   ├── security.py               # Argon2id + session token hashing
│   │   ├── guest_services.py         # Real isolated DHCP/DNS/HTTP/nftables + virtio-serial agent
│   │   ├── skill_tracker.py          # Privacy-safe numeric skill counters & 8-axis radar scores
│   │   ├── lab_server.py             # SSH client (Paramiko) + console PTY
│   │   ├── vm_manager.py             # libvirt CoW overlays, OVS bridges, domif-setlink, capture cleanup
│   │   ├── guacamole_proxy.py        # WS <-> guacd VNC tunnel (8 MiB frame limit)
│   │   ├── detection.py              # 4-rule engine + tshark TSV / -V / -x inspector
│   │   ├── seed_rules.json           # Seed rules used in Practice labs
│   │   ├── seed.py                   # Idempotent seed: teacher, 5 students, ARP Spoofing lesson
│   │   ├── ws_manager.py             # In-memory lab WebSocket fan-out
│   │   └── routers/
│   │       ├── auth.py               # /api/auth/{login,logout,me,change-password}
│   │       ├── health.py             # /api/health
│   │       ├── labs.py               # /api/labs/* + WS sync, console, desktop
│   │       ├── lab_capture.py        # /api/labs/{id}/capture/*
│   │       ├── teacher.py            # /api/teacher/* (router-level require_teacher)
│   │       ├── teacher_lessons.py    # Versioned authoring, rules, topology
│   │       ├── student.py            # /api/student/overview, /api/student/progress
│   │       └── student_lessons.py    # Browse, start, submit, check-packet, notes, bookmark
│   └── tests/                        # 46 pytest tests (real PostgreSQL *_test DB)
└── frontend/
    ├── index.html                    # Inter + JetBrains Mono
    └── src/
        ├── index.css                 # Tailwind v4 light theme (teal student / navy teacher)
        ├── api.ts / types.ts / App.tsx
        └── components/
            ├── LoginView.tsx               # Student (teal) & Instructor (navy) pill portals
            ├── TeacherDashboard.tsx        # Navy Control Center, KPI strip, directory, quick tools
            ├── TeacherLessonsView.tsx      # Draft/publish authoring, 4-rule form, topology editor
            ├── StudentDashboard.tsx        # My Progress tab, Skills Web Tracker, domain bars, Account
            ├── SkillsRadarPanel.tsx        # Interactive 8-axis SVG spider-web/radar chart & breakdown
            ├── StudentLessonsView.tsx      # 3-col Lab Plan / Workspace / Step Check + My Lab Notes
            ├── LearnerReferenceDrawer.tsx  # Searchable command cheatsheet & protocol glossary
            ├── LabWorkspace.tsx            # Full-width topology canvas + 7 devices + floating taskbar
            ├── FloatingWindow.tsx          # Draggable, resizable, minimizable Terminal/Desktop windows
            ├── DeviceInspectorModal.tsx    # Full Device Window: Physical, IP/Routing, DHCP/DNS/HTTP, Firewall, Cables, CLI
            ├── MachinesDrawer.tsx          # Slide-over Machines & Cables drawer
            ├── DeviceNode.tsx              # Host/Attacker/Target node cards + TX/RX pulse
            ├── PacketEdge.tsx              # Live multi-orb protocol-colored packet paths + LEDs
            ├── LessonTopologyPanel.tsx     # Locked/editable draft topology canvas
            ├── CaptureTimelineDock.tsx     # Pinned bottom 5-stage dock + expandable inspector
            ├── VmConsolePane.tsx           # xterm.js + Copy IP/Creds + Clear + Expand + Start recovery
            ├── VmDesktopPane.tsx           # Guacamole VNC viewport
            ├── ReadingContent.tsx          # Safe markdown subset renderer
            └── AccessDenied.tsx            # Server-enforced 403 view
```

---

## 4. Database Tables (Migration `0009_student_skill_stats`)

- **Auth & Security:** `users`, `user_sessions`, `failed_login_attempts`
- **Labs & Runtime:** `labs`, `lab_devices`, `lab_links`
- **Curriculum & Versioning:** `lessons`, `lesson_versions`, `lesson_detection_rules`, `lesson_steps`, `lesson_version_devices`, `lesson_version_links`
- **Learner Progress & Workspace:** `lesson_enrollments`, `student_step_progress`, `student_lesson_notes`, `student_lesson_bookmarks`, `student_skill_stats` (aggregate numeric counters only — never stores raw commands or passwords)

---

## 5. Key API Endpoints

| Area | Endpoints |
|---|---|
| **Auth** | `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`, `POST /api/auth/change-password` |
| **Labs (Owner)** | `GET/POST /api/labs`, `GET/PATCH/DELETE /api/labs/{id}`, `POST /api/labs/{id}/devices`, `PATCH/DELETE /api/labs/{id}/devices/{dev}`, `POST /api/labs/{id}/links`, `DELETE /api/labs/{id}/links/{lk}` |
| **VM Lifecycle & Images** | `GET /api/labs/images`, `POST .../devices/{dev}/{start,stop,reset}`, `POST /api/labs/{id}/runtime/{sync,save}` |
| **Capture & Timeline** | `POST .../capture/{start,stop}`, `GET .../capture/packets`, `GET .../capture/packets/{n}`, `GET .../capture/timeline`, `GET .../capture/pcap` |
| **WebSockets** | `/ws/labs/{id}` (live sync), `/ws/labs/{id}/devices/{dev}/console` (serial PTY), `/ws/labs/{id}/devices/{dev}/desktop` (Guacamole VNC) |
| **Teacher Only (`403` for students)** | `/api/teacher/overview`, `/api/teacher/students/*`, `/api/teacher/lessons/*` (versions, steps, rules, topology, publish) |
| **Student Only** | `GET /api/student/overview`, `GET /api/student/progress`, `GET /api/student/lessons`, `GET /api/student/lessons/{id}`, `POST .../start`, `POST .../runtime/start`, `POST .../steps/{s}/submit`, `POST .../steps/{s}/check-packet`, `GET/PUT .../notes`, `POST .../bookmark` |

---

## 6. How to Run From Scratch (Team Checklist)

1. Ensure PostgreSQL is running with `cyberlabs` and `cyberlabs_test` databases.
2. Copy `backend/.env.example` → `backend/.env` and fill in secrets (never commit `.env`).
3. Keep WSL2 alive:
   ```powershell
   wsl -d Ubuntu -u ubuntu -- exec sleep infinity
   ```
4. Apply migrations and seed:
   ```powershell
   cd C:\dev\labs\backend
   .\.venv\Scripts\alembic.exe upgrade head
   .\.venv\Scripts\python.exe -m app.seed
   ```
5. Build frontend and start FastAPI (serves both API + built SPA on `:8000`):
   ```powershell
   cd C:\dev\labs\frontend
   npm install
   npm run build
   cd C:\dev\labs\backend
   .\.venv\Scripts\uvicorn.exe app.main:app --host 127.0.0.1 --port 8000
   ```
6. Open **`http://127.0.0.1:8000`**.
7. Verify everything:
   ```powershell
   cd C:\dev\labs\backend
   .\.venv\Scripts\ruff.exe check app tests
   .\.venv\Scripts\pytest.exe -q
   ```

### Common Troubleshooting
- **`error: The domain is not running` when opening Terminal:** WSL2 shuts down after ~8 seconds idle if no WSL process is running, stopping libvirt VMs. Run `wsl -d Ubuntu -u ubuntu -- exec sleep infinity` and click **Start** on the VM (or **Start all**). The app now auto-syncs real `virsh domstate` on lab open and on terminal/desktop connect so the badge immediately flips to `STOPPED` instead of showing a fake `RUNNING`.
- **`Origin not allowed`:** Fixed via `is_origin_allowed()` + `:8000` in `ALLOWED_ORIGINS`. If you access via a custom hostname (e.g. cloud domain), add that exact `https://hostname` to `ALLOWED_ORIGINS`.
- **Browser shows old dark UI:** Hard refresh (`Ctrl + Shift + R`) after `npm run build`.
- **Missing OS image (`503`):** Expected until `windows-7.qcow2`, `windows-10.qcow2`, or `metasploitable-2.qcow2` is placed inside `/var/lib/cyberlabs/images`.

---

## 7. Security & Isolation Rules (Non-Negotiable)

- Never attach a lab OVS bridge (`br-*`) to a physical NIC or assign it an IP on the host.
- Run attack commands (`nmap`, `arpspoof`, etc.) **only** inside lab VMs.
- Never commit `backend/.env` or default credentials.
- Never fake VMs, terminal output, or packet captures.
- Ask before running new `sudo` commands or modifying host networking.
- Every lab VM runs from a copy-on-write `qcow2` overlay; default limit is **3 laptops + 1 router** per student (configurable via env vars).

---

## 8. Work Remaining Until MVP Is 100% Done

- [ ] **Supply missing VM images** into `/var/lib/cyberlabs/images`: `windows-7.qcow2`, `windows-10.qcow2`, `metasploitable-2.qcow2`.
- [ ] **Finish Milestone 3 pass criteria:** Boot all 5 OS types from the dropdown + FRR router and confirm real `running` status for each.
- [ ] **Finish Milestone 4 pass criteria:** Open a real Windows desktop inside the browser through Apache Guacamole VNC (Linux terminals + Kali desktop already pass).
- [ ] **Per-switch L2 isolation (known architectural note):** Currently each lab attaches VMs to one OVS bridge (`br-<short>`), and cutting all cables on a VM genuinely sets `virsh domif-setlink down`. Adding separate VLAN tags or OVS bridges per virtual switch will make two separate switches inside the same lab truly L2-isolated from each other.
- [ ] **Clean up leftover demo artifacts (optional):** Remove shut-off legacy `m0-kali` / `m0-ubuntu` libvirt definitions and ~12 KB of old pre-cleanup `.pcap` files in `/var/lib/cyberlabs/captures/`.
- [ ] **Pre-student deployment gate (Milestone 6 final sign-off):** Deploy to the cloud Linux server behind HTTPS (`deploy/Caddyfile.example`), set `APP_ENV=production`, rotate all default/seed passwords, remove `SEED_*_PASSWORD` from `.env`, and verify production boot succeeds.
- [ ] **Optional UX polish:** Add a sample lesson or two for `Ethical Hacking`, `Pentesting`, and `Forensics` so every domain bar in `My Progress` has content right out of the box (currently `ARP Spoofing` is seeded in `Network Security` Basic, plus `basics` draft).

---

## 9. Post-MVP Roadmap (Do NOT Start Until Milestones 0–6 Fully Pass)

From [`AGENTS.md`](./AGENTS.md):
- **#7 Conversation view:** Packets rendered as arrows between two hosts (TCP handshake vs half-open scan visually distinct).
- **#8 Attack overlays:** Target ports light up during scan, login counter for brute force, thicker/hotter links during flood.
- **#9 Red/blue split:** Attacker commands alongside Suricata alerts, plus Ubuntu + `nftables` firewall VM that visibly blocks attack traffic.
- **#10 Discovery mode:** Toggle per lesson; hosts stay hidden in topology and Machines panel until the student's scan receives a response.
- **#11 Teacher grid:** Grid of small live topologies showing each student's current step updating live (target: 5 students).
- **Explicitly excluded:** Grade reports.
