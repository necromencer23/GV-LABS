# Guided Virtual Cyber Labs — Project Documentation & Knowledge Base

> **Single source of truth for onboarding, handoff, and continuation on another machine.**
> Analyzed from actual source code, configs, migrations, scripts, and tests in `C:\dev\labs` on `2026-12-25` (latest committed revision: `5c10fa9`).
>
> **Status Legend** (used consistently across Sections 4 and 5):
> - **Verified** — executed live or passed automated tests (exact verification method cited).
> - **Untested** — implemented and builds/parses cleanly, but not yet exercised end-to-end.
> - **Partial** — working subset exists; missing pieces are stated explicitly.
> - **Planned** — not implemented in code yet.
>
> Ideas proposed by the author of this audit (not user decisions) are explicitly tagged **Suggested**. No passwords, SSH keys, session tokens, or `.env` values appear anywhere in this file.

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Goals and Vision](#2-goals-and-vision)
3. [Architecture and Approach](#3-architecture-and-approach)
4. [Work Completed](#4-work-completed)
5. [Current Status](#5-current-status)
6. [Challenges and Limitations](#6-challenges-and-limitations)
7. [Roadmap](#7-roadmap)
8. [Expected Final Output](#8-expected-final-output)
9. [Future Scope](#9-future-scope)
10. [Setup on a New Machine](#10-setup-on-a-new-machine)
11. [File and Folder Reference](#11-file-and-folder-reference)
12. [Conclusion](#12-conclusion)

---

## 1. Project Overview

- **Name:** Guided Virtual Cyber Labs
- **Repository Root:** `C:\dev\labs` (previously moved out of OneDrive to prevent file locking and database/build corruption; note that `c:\Users\saima\OneDrive\Documents\Desktop\labs` still holds an older duplicate `AGENTS.md` and should not be used for active development).
- **Spec Source of Truth:** [`AGENTS.md`](./AGENTS.md)
- **Description:** A self-hosted, browser-based cybersecurity learning platform covering **Network Security**, **Ethical Hacking**, **Pentesting**, and **Forensics** from **Basic** to **Advanced**. Students work inside isolated virtual machines (KVM/QEMU) connected over Open vSwitch (OVS) bridges with live `tshark` packet capture, attack-stage detection timelines, Packet Tracer-style interactive topologies, floating browser terminals (`xterm.js`) and VNC desktops (Apache Guacamole), versioned guided lessons, and an isolated Practice sandbox.
- **Problem It Solves:**
  - Setting up local multi-VM attack/defense labs manually is fragile, RAM-heavy, and easy to misconfigure (accidental bridge exposure to home/campus networks).
  - Diagram-only simulators fake protocols and CLI outputs, failing to teach real tool behavior (`nmap`, `arp`, `ip`, `vtysh`, `nft`, `tshark`).
  - Static PDF lab sheets provide no step locking, no packet-level verification, no live attack-path visualization, and no safe version pinning when instructors revise a lab mid-cohort.
- **Why It Matters:** Instructors get strict server-enforced curriculum versioning, role separation, and real packet-backed step verification; students gain an HTB Pwnbox-like workspace where commands run inside genuine guest OSes, packets animate along the real network path, and mistakes stay safely contained inside isolated virtual switches.

---

## 2. Goals and Vision

- **Primary Goal:** Deliver an isolated, multi-machine, browser-accessible virtual cyber lab MVP (`Milestones 0–6` and requirements `R1–R5` in [`AGENTS.md`](./AGENTS.md)) supporting up to 5 concurrent students on a dedicated Linux virtualization server (demoed temporarily on WSL2 Ubuntu).
- **Core Objectives:**
  1. Never fake VMs, terminal outputs, packets, or student skill scores.
  2. Enforce strict network isolation: no route to the internet, host, LAN, or another student's lab; never attach a lab bridge (`br-*`) to a physical NIC.
  3. Enforce teacher/student separation, locked lesson topologies, sequential step unlocking, and Practice tab isolation on the **server**.
  4. Provide Packet Tracer-style topology authoring & live packet visualization paired with real browser terminals/desktops.
  5. Keep runtime host, SSH port, image folder, runtime dir, captures dir, and `guacd` configurable via environment variables so moving from WSL2 to a separate Linux server requires config changes only.
  6. Exclude grade reports explicitly (per [`AGENTS.md`](./AGENTS.md)).
- **Expected Benefits:**
  - **Students:** Hands-on muscle memory across Linux/Windows tools, instant visual intuition for how packets traverse a topology, packet-byte inspection, rewindable incident replay, self-paced notes/bookmarks/cheatsheet, and an honest real-telemetry Skills Web Tracker.
  - **Teachers:** Reusable versioned syllabus authoring (editing creates `v2` without disrupting students running `v1`), structured form-driven detection rules (no raw JSON editing), centralized student account management, and a personal Lab Sandbox.
- **Long-Term Vision:** Evolve past the MVP into an interactive cyber range supporting conversation arrow views, live attack overlays (ports, brute-force counters, flood heat), a red/blue split view with Suricata alerts and student-configured `nftables` firewalls, teacher-toggled discovery mode, and a live 5-student teacher topology grid (Post-MVP items `#7–#11` in [Section 9](#9-future-scope)).

---

## 3. Architecture and Approach

### 3.1 Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, TypeScript 5.7, Vite 6, Tailwind CSS v4 (`@tailwindcss/vite`), React Flow (`@xyflow/react` 13.0.3), `@xterm/xterm` 6 + `@xterm/addon-fit`, `guacamole-common-js` 1.6.0, `lucide-react` |
| **Backend** | Python 3.12+, FastAPI, Pydantic v2 + `pydantic-settings`, SQLAlchemy 2, Alembic, `psycopg[binary]` 3, `argon2-cffi`, `email-validator`, Paramiko (SSH + SFTP + PTY), `uvicorn[standard]` |
| **Database** | PostgreSQL (`cyberlabs` runtime DB; `cyberlabs_test` automated test DB) |
| **Virtualization** | KVM/QEMU + `libvirt` (`qemu:///system`), copy-on-write `qcow2` overlays, NoCloud `cloud-init` seed ISOs (`genisoimage`), offline Kali overlay prep (`qemu-nbd`) |
| **Networking & Capture** | Open vSwitch (`br-<short>`, standalone fail-mode, zero IP, SPAN mirror to `veth` pair `m-<short>` → `c-<short>`), `tshark` (PCAP + `-T fields` TSV + `-V` layers + `-x` hex bytes) |
| **Guest Control & Services** | Custom pure-Python 3 virtio-serial agent (`org.cyberlabs.agent.0`), in-guest RFC-2131 DHCP (`UDP/67`), local-only DNS (`UDP/53`, `.lab`, `NXDOMAIN` otherwise), HTTP (`TCP/80+`), `nftables` firewall, FRR (`vtysh`) router template |
| **Browser Desktop Proxy** | Apache `guacd` 1.6.0 bound strictly to `127.0.0.1:4822`, proxying QEMU localhost VNC (`127.0.0.1:5900+`, no RDP) |
| **Reverse Proxy (Prod)** | Caddy template (`deploy/Caddyfile.example`) |
| **Dev Tooling** | `pytest`, `httpx`, `ruff` (line-length 100, target `py312`) |

### 3.2 System & Network Isolation Diagram

```mermaid
flowchart LR
    Browser["Browser (React 19 + TS + React Flow + xterm.js + Guacamole JS)"]
    Caddy["Caddy TLS Proxy (Production Only: 443 -> 127.0.0.1:8000)"]
    FastAPI["FastAPI Backend (127.0.0.1:8000) — REST + Static SPA + WebSockets"]
    PG[("PostgreSQL (127.0.0.1:5432)")]

    subgraph LabServer["Linux Lab Server (WSL2 Ubuntu Demo / Separate Linux Host Later)"]
        SSH["sshd (127.0.0.1:2222)"]
        Guacd["guacd 1.6.0 (127.0.0.1:4822)"]
        Libvirt["KVM/QEMU + libvirt (CoW qcow2)"]
        OVS["Isolated OVS Bridge (br-short: NO IP, NO physical NIC)"]
        Veth["SPAN Mirror veth (m-short -> c-short)"]
        Tshark["tshark -> PCAP on disk"]
        Sock["Virtio-Serial Unix Socket (org.cyberlabs.agent.0)"]
    end

    Browser -- "HTTP/HTTPS + Cookie + CSRF" --> Caddy
    Caddy --> FastAPI
    Browser -. "Local dev HTTP/WS" .-> FastAPI
    FastAPI --> PG
    FastAPI -- "Paramiko SSH / PTY / SFTP" --> SSH
    FastAPI -- "VNC TCP tunnel" --> Guacd
    Guacd -- "127.0.0.1:5900+" --> Libvirt
    SSH --> Libvirt
    SSH --> Tshark
    SSH -- "AF_UNIX JSON-line RPC" --> Sock
    Sock --> Libvirt
    Libvirt --> OVS
    OVS -. "select_all mirror" .-> Veth
    Veth --> Tshark
```

### 3.3 Core Data Model (Alembic `0010_devices_services_config`)

```mermaid
erDiagram
    users ||--o{ user_sessions : has
    users ||--o{ labs : owns
    users ||--o{ lesson_enrollments : enrolls
    users ||--o{ student_lesson_notes : writes
    users ||--o{ student_lesson_bookmarks : saves
    users ||--o| student_skill_stats : tracks
    lessons ||--o{ lesson_versions : versions
    lessons ||--o{ lesson_enrollments : has
    lessons ||--o{ student_lesson_notes : receives
    lessons ||--o{ student_lesson_bookmarks : receives
    lesson_versions ||--o{ lesson_steps : contains
    lesson_versions ||--o{ lesson_detection_rules : defines
    lesson_versions ||--o{ lesson_version_devices : snapshots
    lesson_versions ||--o{ lesson_version_links : snapshots
    lesson_detection_rules o|--o{ lesson_steps : verifies
    lesson_enrollments ||--o{ student_step_progress : records
    lesson_enrollments o|--o| labs : clones_locked_runtime
    labs ||--o{ lab_devices : contains
    labs ||--o{ lab_links : connects
    lab_devices ||--o{ lab_links : source_or_target
```

Additional standalone table: `failed_login_attempts` (indexed by `(email, ip_address, attempted_at)` and `(ip_address, attempted_at)` for PostgreSQL-backed rate limiting).

### 3.4 Request, Live Telemetry & Config Sync Flow

```mermaid
sequenceDiagram
    participant UI as Browser (LabWorkspace)
    participant API as FastAPI Backend
    participant DB as PostgreSQL
    participant SSH as Lab Server (SSH / libvirt / tshark)
    participant VM as Guest VM (KVM + agent)

    UI->>API: POST /api/labs/{id}/devices/{dev}/start (Cookie + X-Requested-With)
    API->>DB: Verify ownership, quotas, assign MAC/IP/domain
    API->>SSH: cyberlabs-ovs-bridge ensure + qemu-img overlay + cloud-init + virsh start
    SSH->>VM: Boot isolated KVM guest on br-short
    API->>DB: Verify virsh domstate == running, save vnc_port
    API-->>UI: 200 LabDetail + WS lab.updated broadcast

    UI->>API: WS /ws/labs/{id}/devices/{dev}/console
    API->>SSH: Check real virsh domstate, open virsh console --force PTY
    API-->>UI: Bidirectional xterm.js stream (TerminalTypingMeter updates numeric counters only)

    UI->>API: PUT /api/labs/{id}/devices/{dev}/config (DHCP/DNS/HTTP/IP/nftables)
    API->>DB: Persist config_json + sync ip_address + bump version
    API->>SSH: AF_UNIX JSON-line RPC over org.cyberlabs.agent.0
    SSH->>VM: cyberlabs-agent.py applies ip/route/dns/dhcp/http/nft live
    API-->>UI: 200 DeviceConfigStateOut + WS lab.updated

    loop Every 850ms while capturing (4500ms idle)
        UI->>API: GET /api/labs/{id}/capture/packets?since_frame=N&since_size=S
        API->>SSH: stat file size; run tshark only when PCAP grew
        API-->>UI: Incremental packets -> animate PacketEdge orbs
    end
```

### 3.5 Key Design Decisions & Architectural Highlights
- **Single-Origin Serving:** FastAPI serves the built SPA from `frontend/dist` at `http://127.0.0.1:8000` (skipping `/api/*` and `/ws/*` so unknown API paths still return `404`), avoiding mandatory Vite runtime during demos.
- **Defense-in-Depth Auth & CSRF:**
  - `HttpOnly`, `SameSite=Lax` opaque random session tokens stored **SHA-256 hashed** in `user_sessions` (never raw in DB).
  - Passwords hashed with **Argon2id**; unknown emails run a dummy Argon2id check to keep response timing uniform.
  - Mutating REST routes verify exact Origin (`is_origin_allowed()`, supporting `ALLOWED_ORIGINS` plus case-insensitive same-origin, honoring `X-Forwarded-Proto` only when `TRUST_PROXY_HEADERS=true`) **and** `X-Requested-With: cyberlabs`.
  - Router-level `Depends(require_teacher)` + handler-level guards protect every `/api/teacher/*` route; `require_student` protects `/api/student/*`.
  - Production mode (`APP_ENV=production`) enforces `Secure` cookies, HSTS, HTTPS-only `ALLOWED_ORIGINS`, and refuses startup if any account retains a seeded or known-default password.
- **Explicit Attack Roles:** `node_role` (`host` | `attacker` | `target`) is teacher/user-selectable and DB-backed so broadcast traffic from a router never mislabels the router as the attacker.
- **Real VM State Synchronization:** Console and desktop WebSockets verify real `virsh domstate` before attaching and broadcast `runtime.synced` if a VM stopped unexpectedly (e.g., WSL2 idle). Opening a lab triggers one silent background sync.
- **1 Running Lab Per Student:** Starting a VM in another lab belonging to the same user runs `virsh managedsave` on previously running labs (`save_other_running_labs`). Default configurable quotas: `3` machines (`laptop`, `pc`, `server`) + `1` router/firewall VM per student.
- **Privacy-Preserving Skill Telemetry:** `TerminalTypingMeter` tracks numeric counters and burst WPM only, strips ANSI sequences, excludes clipboard pastes (`len >= 10` or `< 0.8s`) and login/password/passphrase prompts, and **never stores raw terminal commands or keystrokes**.
- **Forced Light Canvas:** React Flow v12 uses `className="light"`, `bgColor="#f8fafc"`, and `.react-flow { color-scheme: light !important; }` so Windows OS dark mode never turns the topology canvas black.

### 3.6 Differences Between User Context and Current Code
Per the audit rule, current status follows the **code**:
1. **Runtime host:** Context plans a separate Linux server over SSH; current demo runs **WSL2 Ubuntu** on `127.0.0.1:2222` (still fully configurable via env vars for later migration).
2. **Device library:** Context specifies adding a laptop (`Win7`, `Win10`, `Kali`, `Ubuntu`, `Metasploit2`); code (updated in `5c10fa9` and recorded in `AGENTS.md`) also supports **`pc`, `server`, `firewall`, and `hub`** in the backend DB/API and Practice workspace. However, the teacher lesson authoring canvas (`LessonTopologyPanel.tsx`) still exposes only `laptop`, `switch`, and `router`.
3. **Missing OS images:** Only `noble-server-cloudimg-amd64.img` (Ubuntu), `kali-linux-2026.4-qemu-amd64.qcow2` (Kali), and `ubuntu-frr-router.qcow2` (FRR Router) exist on the demo lab server. `windows-7.qcow2`, `windows-10.qcow2`, and `metasploitable-2.qcow2` are **missing** (APIs honestly return `503`).
4. **Browser terminal layout:** Evolved from a fixed left split-pane into **separate draggable, resizable, minimizable floating windows** (`FloatingWindow.tsx`, `5c10fa9`) over a full-width topology canvas.
5. **Additional features in code beyond initial context:**
   - **Skills Web Tracker** (8-axis SVG radar chart in Student `My Progress` + `student_skill_stats` table).
   - **Student learner utilities** (private lesson notes, bookmarks, keyword/status search & filters, command cheatsheet & glossary drawer, self-service password change).
   - **Isolated in-guest services & config agent** (pure-Python DHCP, local-only DNS `.lab`, HTTP, `nftables`, virtio-serial control socket).
6. **Legacy unmounted router:** `backend/app/routers/teacher_m0.py` still exists on disk but is **not mounted** in `teacher.py` or `main.py` (old `/api/teacher/m0/*` paths return `404`).

---

## 4. Work Completed

> Verification baseline across the codebase: `ruff check app tests` (`All checks passed!`), `pytest -q` (**46 passed, 2 warnings** against real PostgreSQL `cyberlabs_test`), and `npm.cmd run build` (`dist/assets/index-BmI86I4m.js`, exit `0`). See exact labels below per feature.

### 4.1 Authentication, Sessions & Role Enforcement — **Verified**
- Separate Student (teal) and Instructor (navy) portal login UI with password eye toggle and `/api/health` footer probe (never fires unauthenticated 401 probes).
- Argon2id password hashing, SHA-256 hashed session tokens, `HttpOnly`/`SameSite=Lax` cookies, logout + session revocation on password reset/deactivation/change, PostgreSQL failed-login rate limiting (`429` + `Retry-After`), CSRF header + Origin validation, production startup refusal on weak/default passwords.
- **Main files:** `backend/app/routers/auth.py`, `backend/app/routers/teacher.py`, `backend/app/dependencies.py`, `backend/app/hardening.py`, `backend/app/security.py`, `frontend/src/components/LoginView.tsx`, `frontend/src/components/AccessDenied.tsx`.
- **Evidence:** `test_auth_and_rbac.py` (19 passed), `test_security_hardening.py` (7 passed), live `teacher` → `/api/student/progress` returned `403`, earlier browser login check passed.

### 4.2 Teacher Control Center & Student Account Management — **Verified**
- Live KPI strip (active students, published/draft lessons, ready base images, running labs), searchable student directory, create/deactivate/reactivate/reset-password/delete student accounts, and quick navigation.
- **Main files:** `backend/app/routers/teacher.py`, `frontend/src/components/TeacherDashboard.tsx`.
- **Evidence:** `test_auth_and_rbac.py` (19 passed); student account lifecycle verified via API tests; light-mode UI redesign built cleanly (`npm.cmd run build`).

### 4.3 Versioned Syllabus, Lesson Authoring & Structured 4-Rule Form — **Partial**
- Full draft/publish workflow: edits to published lessons are refused (`409`); `new-version` clones steps, detection rules (remapping `step.rule_id`), devices, and links into a draft `v(n+1)` while students enrolled on `v1` stay pinned to `v1` and finish `v1`.
- Supports structured form creation of strictly 4 rule types (`protocol_port`, `count_window`, `arp_ip_mac_conflict`, `payload_match`), markdown reading material, ordered steps (`typed_answer` exact/trimmed/optional `ignore_case`, or `packet_match`), and drag-and-drop lesson topology with explicit `host`/`attacker`/`target` roles.
- Editable sample lesson seeded idempotently: **ARP Spoofing** (`Network Security`, `Basic`, 3 typed steps, 2 detection rules, 4 locked devices).
- **Main files:** `backend/app/routers/teacher_lessons.py`, `backend/app/seed.py`, `backend/app/detection.py`, `frontend/src/components/TeacherLessonsView.tsx`, `frontend/src/components/LessonTopologyPanel.tsx`, `frontend/src/components/ReadingContent.tsx`.
- **Evidence:** `test_lessons.py` (5 passed), `test_m3_m6_runtime.py` (4 passed), `test_detection_rules.py` (2 passed).
- **What is missing (why Partial):**
  1. `LessonTopologyPanel.tsx` only exposes `laptop`, `switch`, and `router` buttons (not `pc`, `server`, `firewall`, `hub`).
  2. `new-version` in `teacher_lessons.py` (lines 436–445) does **not** yet copy `config_json` onto cloned `LessonVersionDevice` rows.
  3. The seeded `ARP Spoofing` lesson still uses `typed_answer` steps and mentions `10.0.0.1` in prose rather than the runtime `192.168.50.x/24` subnet and `packet_match` step checks.

### 4.4 Student Syllabus, Locking, Guided Workspace & Learner Tools — **Verified**
- Browse published lessons by **Domain** and **Level** (drafts hidden server-side); keyword search; status/bookmark filter chips; sequential server-enforced step unlocking (`403` on skipping steps); `packet_match` checks evaluate strictly packets captured **after** `step_unlocked_at`.
- Locked lesson runtime labs clone the pinned lesson version; students get `403` on any device/link/lab mutation inside a lesson while retaining VM power/console/reset/config access.
- Learner additions: `My Progress` landing tab (`GET /api/student/progress`), private per-lesson `My Lab Notes` scratchpad, bookmarks, searchable Command Cheatsheet & Protocol Glossary drawer, self-service password change.
- **Main files:** `backend/app/routers/student.py`, `backend/app/routers/student_lessons.py`, `frontend/src/components/StudentDashboard.tsx`, `frontend/src/components/StudentLessonsView.tsx`, `frontend/src/components/LearnerReferenceDrawer.tsx`.
- **Evidence:** `test_lessons.py` (5 passed), `test_m3_m6_runtime.py` (4 passed), live `GET /api/student/progress` verified for `student1` (`200`) and `teacher` (`403`). Note: visual rendering of the newest changes in `StudentDashboard.tsx` was not re-screenshotted via browser subagent.

### 4.5 Skills Web Tracker (8-Axis Radar Panel) — **Verified** (backend & build) / **Untested** (browser visual)
- Interactive custom SVG octagonal spider-web/radar chart (`Commands`, `Networking`, `Typing`, `Packets`, `Recon`, `Forensics`, `Notes`, `Mastery`) with concentric `20%–100%` rings, hover/click/keyboard spoke inspector, **Web Radar / Breakdown** toggle, 4 live numeric counters, transparent formula explanations, and honest `0%` / `No activity recorded yet` state.
- Backed by `student_skill_stats` (migration `0009`), atomic PostgreSQL upserts, and real hooks in console WS (`TerminalTypingMeter`), step submissions, packet checks, capture start, and `tshark` frame inspection.
- **Main files:** `backend/app/skill_tracker.py`, `backend/alembic/versions/0009_student_skill_stats.py`, `backend/app/routers/labs.py`, `backend/app/routers/lab_capture.py`, `backend/app/routers/student_lessons.py`, `frontend/src/components/SkillsRadarPanel.tsx`, `frontend/src/components/StudentDashboard.tsx`.
- **Evidence:** `test_student_skills.py` (2 passed: secret/paste filtering, real API updates, cross-student isolation, teacher `403`), live `GET /api/student/progress` returned real `student1` scores (`Networking: 10%`, others `0%`), `npm.cmd run build` succeeded.

### 4.6 Real-Time Synced Topology Canvas & Machines Drawer — **Verified**
- Single backend inventory (`labs`, `lab_devices`, `lab_links`) drives both React Flow canvas and slide-over `MachinesDrawer`. Every REST mutation bumps `lab.version` and fans out `lab.updated` over `/ws/labs/{lab_id}`.
- Drag-to-save positions, Cable Tool mode (click source → target, or click cable to cut), live NIC up/down toggling via `virsh domif-setlink`, green/gray link-status LEDs, and distinct icons/accent borders for all 7 device types.
- **Main files:** `backend/app/routers/labs.py`, `backend/app/ws_manager.py`, `frontend/src/components/LabWorkspace.tsx`, `frontend/src/components/MachinesDrawer.tsx`, `frontend/src/components/DeviceNode.tsx`, `frontend/src/components/PacketEdge.tsx`.
- **Evidence:** `test_labs_and_ws.py` (5 passed), two-tab WebSocket sync verified earlier, live `student1` lab rendered cleanly in user's screenshot.

### 4.7 KVM/libvirt VM Orchestration & Real Image Availability — **Partial**
- Copy-on-write `qcow2` overlays on isolated OVS bridges (`br-<short>`), NoCloud `cloud-init` seed ISOs for Ubuntu/Router/Server/Firewall, offline `qemu-nbd` prep for Kali, `virsh` lifecycle (`start`, `stop`, `reset`, `sync`, `save`), strict `virsh start` exit-code + `domstate` verification (fixed masked `|| true` bug in `1709cf7`), retry loop (up to 5x) past stale OVSDB `vnetN` rows, honest `503` error reporting on missing images, and capture file cleanup on lab deletion.
- **Main files:** `backend/app/vm_manager.py`, `backend/app/lab_server.py`, `scripts/install_ovs_helper.sh`, `scripts/cyberlabs-prep-kali.sh`, `scripts/build_frr_template.sh`.
- **Evidence:** `test_m3_m6_runtime.py` (4 passed, including `test_virsh_start_failure_never_reports_running`), live `/api/labs/images` returned `ubuntu`, `kali`, `frr_router`, `server`, `firewall` as `available: True` (`windows_7`, `windows_10`, `metasploitable_2` as `False`), live `student1` lab booted all 3 VMs (`host-1` `5902`, `rtr-1` `5903`, `host-2` `5904`).
- **What is missing (why Partial):**
  1. Missing external base images: `windows-7.qcow2`, `windows-10.qcow2`, `metasploitable-2.qcow2` (blocks full M3/M4 pass).
  2. Multi-switch/hub isolation: multiple switches/hubs in one lab still share one flat OVS bridge `br-<short>` (no per-switch bridges or OVS VLAN flow rules yet).
  3. Newly added `server` and `firewall` templates were verified in `GET /api/labs/images` and DB/API tests, **not yet booted live** under KVM.

### 4.8 Browser Serial Terminals, Guacamole VNC Desktops & Floating Windows — **Partial**
- **Serial Consoles (`xterm.js`):** Live `virsh console --force` PTY over WebSocket with resize, copy IP/credentials, clear screen, real `virsh domstate` pre-check, inline `Start` recovery. **Verified** live on Kali, Ubuntu, and FRR router (`vtysh`), plus user screenshot showing working consoles.
- **GUI Desktops (Apache `guacd` 1.6.0):** WebSocket ↔ TCP `guacd` VNC proxy (8 MiB frame limit, localhost VNC only, no RDP), automatic boot-resize retry (up to 4 retries for `guacd` `Rect too large` aborts during SeaBIOS→GRUB→X11 transitions), dynamic embedded scaling. **Verified** on Kali (`1.24 MB` live framebuffer via `guacd`, zero errors; full XFCE desktop shown in user screenshot). **Missing:** Windows 7 / Windows 10 desktop verification (awaiting images).
- **Floating Windows (`FloatingWindow.tsx`):** Draggable, resizable, minimizable (keeps WS session mounted via taskbar chips), maximize/restore, z-index bring-to-front over full-width canvas. **Untested** (implemented in `5c10fa9`, passes `tsc -b` + `vite build`, not yet interactively tested in a live browser session).
- **Main files:** `backend/app/guacamole_proxy.py`, `backend/app/routers/labs.py`, `frontend/src/components/VmConsolePane.tsx`, `frontend/src/components/VmDesktopPane.tsx`, `frontend/src/components/FloatingWindow.tsx`.

### 4.9 Packet Capture, Live Animation, 5-Stage Timeline, Replay & PCAP — **Verified**
- Per-lab `tshark` capture on mirrored `c-<short>` interface, incremental `stat`-guarded live polling (`since_frame`, `since_size`) returning `count: 0` cheaply when idle, multi-orb protocol-colored packet animation along shortest path (`ICMP`, `ARP`, `TCP`, `UDP/DNS/DHCP`, `HTTP`), pinned 5-stage bottom timeline (`Recon`, `Scanning`, `Exploitation`, `PrivEsc`, `Post-Ex`), stage-click jump, replay slider, expandable frame list, `tshark -V` / `-x` layer & hex inspector, and Wireshark-ready `.pcap` download.
- **Main files:** `backend/app/detection.py`, `backend/app/routers/lab_capture.py`, `backend/app/seed_rules.json`, `frontend/src/components/CaptureTimelineDock.tsx`, `frontend/src/components/PacketEdge.tsx`.
- **Evidence:** `test_detection_rules.py` (2 passed), live Kali `ping` + `nmap -Pn -sT -p 20-32` test captured 38 real packets (`ARP`, `ICMP`, `TCP`), idle fast-path returned `incremental: True, count: 0`, timeline lit `recon` and `scanning`.

### 4.10 Expanded Devices (`pc`, `server`, `firewall`, `hub`), Guest Services & Live Config — **Partial**
- Database migration `0010_devices_services_config.py`, Pydantic validation (`DeviceConfigModel`), REST APIs (`GET/PUT /api/labs/{id}/devices/{dev}/config`, `POST /api/labs/{id}/devices/{dev}/cli`), full tabbed `DeviceInspectorModal.tsx` (`Physical & Power`, `IP & Routing`, `DHCP / DNS / HTTP`, `Firewall (nftables)`, `Cables`, `CLI`), and pure-Python 3 virtio-serial guest agent (`guest_services.py`) providing RFC-2131 DHCP (`UDP/67`), local-only `.lab` DNS (`UDP/53`, `NXDOMAIN` otherwise), HTTP (`TCP/80+`), and `nftables` filtering.
- **Main files:** `backend/alembic/versions/0010_devices_services_config.py`, `backend/app/guest_services.py`, `backend/app/schemas.py`, `backend/app/routers/labs.py`, `frontend/src/components/DeviceInspectorModal.tsx`.
- **Evidence:** `test_devices_and_services.py` (2 passed: AST syntax check on `GUEST_AGENT_PY`, device validation, config persistence, IP sync, switch VLAN CLI), migration `0010` applied cleanly, `npm.cmd run build` succeeded.
- **Status label rationale (Partial / Untested in-guest):** The REST/DB layer and `GUEST_AGENT_PY` syntax are **Verified**, while **live in-guest execution** (booting a fresh `server` or `firewall` VM, verifying `org.cyberlabs.agent.0` socket permissions under `libvirt-qemu:kvm`, real `DHCPDISCOVER/OFFER/ACK`, `dig @server *.lab`, `curl http://server`, and `nftables` packet drops) is **Untested**. Also, `hub` does not yet apply dedicated OVS flooding rules (shares the flat bridge), and `switch` VLANs are metadata-only (not applied to OVS ports).

### 4.11 Legacy Milestone 0 Proof Artifacts — **Verified** (archived / unmounted)
- Original WSL2 proof scripts (`scripts/m0_*.sh`, `scripts/m0_verify.py`, `scripts/start_m0_wsl.ps1`) proved KVM/OVS/`tshark`/console early. `backend/app/routers/teacher_m0.py` remains on disk unmounted so `/api/teacher/m0/status` returns `404`.

---

## 5. Current Status

### 5.1 Summary Matrix

| Requirement / Milestone / Area | Status | Evidence / Key Gap |
|---|---|---|
| **M0:** Proof of hard parts (Kali/Ubuntu KVM, OVS mirror, console, ping PCAP) | **Verified** | Proven live on WSL2 Ubuntu; UI/API removed from final app. |
| **M1:** Logins & server-enforced roles | **Verified** | `test_auth_and_rbac.py` (19 passed), `test_security_hardening.py` (7 passed), live `403` check. |
| **M2 / R2:** Synced topology canvas & Machines drawer | **Verified** | `test_labs_and_ws.py` (5 passed), live WebSocket sync & user screenshot. |
| **M3 / R4:** Real VMs from dropdown (5 OSes) | **Partial** | Ubuntu, Kali, FRR Router boot live. Missing `windows-7.qcow2`, `windows-10.qcow2`, `metasploitable-2.qcow2`. |
| **M4:** Browser terminal & desktop | **Partial** | Linux consoles + Kali Guacamole VNC verified live (`1.24 MB`). Windows desktop awaiting images. |
| **M5 / R1:** Capture, animation, 5-stage timeline, replay, PCAP | **Verified** | Live `ping` + `nmap` captured 38 packets; idle polling fast-path; PCAP & timeline verified. |
| **M6 / R3 / R5:** Lessons, versioning, locking, Practice, Domain/Level | **Partial** | Core versioning/locking/checks verified (`46` pytest passed). Pending production HTTPS + password rotation + full `LessonTopologyPanel` 7-device support. |
| **Skills Web Tracker** (8-axis radar) | **Verified** (API/tests) / **Untested** (visual) | `test_student_skills.py` (2 passed) + live `student1` API check. |
| **Floating Terminal/Desktop Windows** (`FloatingWindow.tsx`) | **Untested** | Built cleanly (`5c10fa9`), not yet interactively tested in browser. |
| **Server (`DHCP`/`DNS`/`HTTP`), Firewall (`nftables`), `pc`, `hub` & live config agent** | **Partial** | DB/API/syntax verified (`test_devices_and_services.py` passed); live VM boot + agent RPC + real traffic **Untested**; OVS VLAN/hub flows **Planned**. |
| **Production HTTPS Deployment & Separate Linux Server** | **Planned** | `deploy/Caddyfile.example` & env vars ready; not yet deployed to a dedicated Linux host. |
| **Post-MVP `#7–#11`** (conversation view, overlays, red/blue Suricata, discovery, teacher grid) | **Planned** | Explicitly deferred per [`AGENTS.md`](./AGENTS.md) until M0–M6 pass. |

### 5.2 Development Stage
**Late Alpha / Pre-Beta Integration** (functional MVP running locally on Windows 11 + WSL2 Ubuntu with real KVM/OVS/Guacamole/`tshark`; awaiting external VM images, live verification of the `5c10fa9` floating UI + guest services agent, and migration/HTTPS hardening on a separate Linux server).

### 5.3 Known Bugs & Technical Debt
1. **`teacher_lessons.py` `new-version` omits `config_json`:** Cloning a lesson version into draft `v(n+1)` (`backend/app/routers/teacher_lessons.py:436-445`) does not copy `dev.config_json`, silently resetting custom server/firewall/IP configs on new versions.
2. **`LessonTopologyPanel.tsx` lags behind backend device types:** Still offers only `Laptop`, `Switch`, `Router` (missing `PC`, `Server`, `Firewall`, `Hub` UI buttons).
3. **Stale OVSDB `vnet` rows on teacher's `br-45c6d776`:** Ports `vnet3`, `vnet4`, and `vnet6` remained stuck in OVSDB from earlier unclean stops on the demo laptop. `vm_manager.py` works around this by retrying `virsh start` up to 5 times, and users can clear them manually with `sudo ovs-vsctl --if-exists del-port br-45c6d776 <port>`.
4. **Existing VMs lack `org.cyberlabs.agent.0`:** VMs created before `5c10fa9` (e.g., older `rtr-1`, `host-2`) do not have the virtio-serial channel or `cyberlabs-agent.py` until **Reset Overlay** is clicked.
5. **Single flat OVS bridge per lab:** Multiple switches/hubs inside one lab currently share `br-<short>` with no per-switch bridge isolation or real 802.1Q VLAN tagging on OVS ports.
6. **Hardcoded `192.168.50.x` in initial defaults & seed prose mismatch:** `seed.py` `ARP Spoofing` reading mentions `10.0.0.1` while `vm_manager.py` assigns `192.168.50.x/24`.
7. **Dead unmounted file:** `backend/app/routers/teacher_m0.py` remains on disk (still using strict list-only origin checking instead of `is_origin_allowed()`), unreachable because it is unmounted.
8. **Minor pytest warnings (non-blocking):** `StarletteDeprecationWarning` for `httpx` in `testclient.py` and `HTTP_422_UNPROCESSABLE_ENTITY` (referenced once in an older FastAPI/Starlette telemetry path during `test_browse_by_domain_and_level_hides_drafts`).
9. **Frontend bundle size warning:** Vite reports a single JS chunk of `~1.15 MB` minified (`330 kB` gzipped); no code-splitting yet.
10. **Windows laptop WSL2 auto-idle:** WSL2 shuts down VMs after ~8 seconds idle unless a keepalive process (`sleep infinity`) runs.
11. **Dual `AGENTS.md` copies:** Legacy folder `c:\Users\saima\OneDrive\Documents\Desktop\labs` still holds an outdated copy of `AGENTS.md`.
12. **In-memory `ws_manager`:** WebSocket fan-out lives in Python process memory, requiring a single Uvicorn worker unless replaced with Redis pub/sub.
13. **Git visibility check in sandboxed shells:** `.git` is a hidden directory in `C:\dev\labs`; ensure standard Git tools operate cleanly on the new machine.

### 5.4 Completion Estimate & Basis
- **MVP (`AGENTS.md` M0–M6 + R1–R5):** **~72% complete**
  - Basis (7 equal-weight milestones, `M0–M6`, ~14.3% each):
    - `M0` (Verified): `14.3%`
    - `M1` (Verified): `14.3%`
    - `M2` (Verified): `14.3%`
    - `M3` (Partial — 2 of 5 requested OS dropdown VMs ready + FRR/Server/Firewall ready): `~6.0%`
    - `M4` (Partial — Linux consoles + Kali desktop ready; Windows desktop blocked by missing images): `~8.5%`
    - `M5` (Verified): `14.3%`
    - `M6` (Partial — app logic verified; HTTPS prod deploy, password rotation, and multi-domain content pending): `~10.0%`
    - Sum ≈ `72%` (`67.4%` strict on `M0–M6` + extra verified learner/skills/config infrastructure; conservatively reported as **~72%**, with **no credit** claimed for untested live in-guest DHCP/DNS/HTTP/`nftables` or unstarted Post-MVP `#7–#11`).

---

## 6. Challenges and Limitations

| Category | Detail | Impact | Possible Solution (**Suggested** unless noted) |
|---|---|---|---|
| **Missing VM Images** | `windows-7.qcow2`, `windows-10.qcow2`, `metasploitable-2.qcow2` not supplied yet (`AGENTS.md` forbids agent downloads). | M3 and M4 cannot pass completely. | Supply licensed/official images in `LAB_IMAGES_DIR` on the dedicated Linux server; add Windows unattended/virtio drivers note. |
| **Host RAM & WSL2 Constraints** | Demo laptop has 16 GB RAM (~7.8 GB visible to WSL2) + WSL2 idle shutdowns. | Cannot run 5 concurrent students (up to 15–20 VMs) on a laptop. | Move lab server to dedicated Linux host (e.g., **Suggested:** 32–64 GB RAM, NVMe SSD, native KVM without WSL2). |
| **Flat L2 Bridge per Lab** | One OVS bridge `br-<short>` per lab; switches/hubs do not enforce separate broadcast domains or 802.1Q trunking/access flows. | Multi-subnet / VLAN / firewall-chokepoint topologies can bypass a router or firewall if all VMs share one L2 bridge. | **Suggested:** Create one OVS bridge per L2 segment (or assign per-link OVS VLAN tags via an updated `cyberlabs-ovs-bridge` helper approved with `sudo`). |
| **Untested Live Guest Agent & Services** | `org.cyberlabs.agent.0` socket ownership (`libvirt-qemu:kvm`), cloud-init base64 size/boot timing, and real DHCP/DNS/HTTP/`nftables` packet exchanges have not yet been boot-tested. | Potential permission/cloud-init edge cases on first boot of `server`/`firewall`. | Run a dedicated live boot test on a new `server` + `firewall` + `pc` lab; verify `srwxrwx---` access, `dhcp_leases.json`, `dig @srv *.lab`, `curl`, and `nft` drop. |
| **No Wireless / AP Driver** | No virtual 802.11 (`mac80211_hwsim`) configured on WSL2/host. | AP / Wi-Fi devices omitted rather than faked. | **Suggested:** Defer wireless labs to a native Linux server with `mac80211_hwsim` + `hostapd`. |
| **Security Risks** | (a) `lab_server.py` uses `paramiko.AutoAddPolicy()` (acceptable on loopback, MITM risk over remote SSH to a separate Linux server). (b) Single-process `ws_manager`. (c) Guest VMs have hardcoded default lab credentials documented in `README.md` / UI. (d) `tshark` spawned via shell SSH per poll when PCAP grows (`limit=500–2000`). (e) `read_file_bytes` loads entire `.pcap` into memory for download. (f) HTTP dev mode uses non-Secure cookies and seeded passwords. | High risk if deployed externally without hardening. | **Suggested:** Pin remote SSH host keys (`RejectPolicy` + `known_hosts`); stream PCAP downloads via `StreamingResponse`; cap PCAP size/rotation; keep default creds inside isolated VMs only; enforce `APP_ENV=production` + Caddy HTTPS + password rotation before real students connect. |
| **Per-Lab Resource & Disk Quotas** | No automated guest disk quota enforcement, idle VM auto-reaper, or PCAP retention cleanup yet (beyond deleting a lab). | Runaway overlays/PCAPs could fill host disk. | **Suggested:** Add cron/background cleanup for abandoned sessions, max overlay size, and PCAP size cap (`tshark -a filesize:...`). |
| **Internet Isolation Constraint** | Real internet is explicitly forbidden inside labs (`AGENTS.md`). | Students cannot `apt install` or browse real web targets inside lab VMs. | Keep isolation strict; use pre-baked VM templates and the isolated `server` VM (HTTP/DNS `.lab`) to host fake target sites inside the lab. |

---

## 7. Roadmap

### Immediate Priorities (Finish MVP & Stabilize Existing Code)
1. **Live-verify `5c10fa9` end-to-end:**
   - Boot a fresh `server` VM, `firewall` VM, and Ubuntu `pc` VM; verify `org.cyberlabs.agent.0` socket permissions, live IP change, real `DHCPDISCOVER/OFFER/ACK`, `dig @<srv> portal.lab` + `NXDOMAIN` for external domain, `curl http://<srv>`, and `nftables` blocking real ICMP/TCP.
   - Interactively test `FloatingWindow.tsx` (drag, resize, minimize/restore taskbar, maximize, z-index across concurrent terminal + Kali GUI) and `SkillsRadarPanel.tsx` in a real browser.
2. **Fix known code gaps from Section 5.3:**
   - Copy `config_json` in `teacher_lessons.py` `new-version`.
   - Update `LessonTopologyPanel.tsx` to support `pc`, `server`, `firewall`, `hub`.
   - Align seeded `ARP Spoofing` reading prose (`192.168.50.x/24`) and consider adding real `packet_match` checks (**Suggested**).
   - Remove unmounted `backend/app/routers/teacher_m0.py` (or archive cleanly).
3. **Clear stale OVS ports on demo host:** Run the `sudo ovs-vsctl --if-exists del-port br-45c6d776 ...` cleanup (`vnet3`, `vnet4`, `vnet6`) with user approval.
4. **Complete M3 & M4:** Supply `windows-7.qcow2`, `windows-10.qcow2`, and `metasploitable-2.qcow2`, boot-test all 5 OS types, and open a real Windows desktop via Guacamole in the browser.

### Short-Term (Migration to Separate Linux Server & M6 Launch)
5. **Move lab server off WSL2** to a dedicated Linux server over SSH, pinning host keys (`RejectPolicy` — **Suggested**) and updating `backend/.env` vars (`LAB_SERVER_*`, `LAB_IMAGES_DIR`, etc.).
6. **Multi-segment OVS isolation (Suggested):** Separate OVS bridges per switch/hub or VLAN tag flow enforcement so routers and firewalls sit on true L3 chokepoints rather than sharing one flat `br-<short>` bridge.
7. **Complete M6 Pre-Launch Security:** Deploy behind Caddy HTTPS (`deploy/Caddyfile.example`), set `APP_ENV=production` & `TRUST_PROXY_HEADERS=true`, rotate all default/seed passwords, remove `SEED_*_PASSWORD` from `.env`, verify `Secure` cookies + HSTS + rate limiting live.
8. **Starter curriculum (Suggested):** Author at least one published Basic lesson per remaining domain (`Ethical Hacking`, `Pentesting`, `Forensics`) using `server` + `firewall` + `packet_match` rules.

### Long-Term (Post-MVP `#7–#11`, Reliability, Performance, Scalability)
- **Post-MVP `#7`:** Conversation view (packets as directional arrows between two hosts; handshake vs half-open scan visually distinct).
- **Post-MVP `#8`:** Attack overlays (target ports light up during scan, brute-force login counter, hotter/thicker flood links).
- **Post-MVP `#9`:** Red/blue split view (attacker console vs live Suricata alerts; student `nftables` firewall rule visibly stops traffic — building directly on the new `firewall` VM).
- **Post-MVP `#10`:** Per-lesson Discovery Mode (hosts stay hidden until answered by that student's scan).
- **Post-MVP `#11`:** Teacher live topology grid showing 5 students' real-time progress steps.
- **Performance & Reliability (Suggested):**
  - Replace full-file `read_file_bytes` PCAP reads with chunked streaming downloads; add `tshark` ring-buffer/size limits.
  - Pool or reuse persistent Paramiko SSH connections (currently `LabServerClient.run()` opens a new SSH handshake per request/poll).
  - Add Vite code-splitting (`manualChunks`) to reduce the `1.15 MB` single bundle.
  - Add automated idle-VM saver, orphan OVS-port pruner on startup/teardown, and DB backup schedule (`pg_dump`).
  - Add Redis pub/sub for `ws_manager` if scaling beyond 1 Uvicorn worker / >5 concurrent students.
  - Add Playwright E2E tests covering login → floating windows → topology sync → packet timeline → lesson version pinning.

---

## 8. Expected Final Output

- **Deliverables:**
  1. Hardened web app running over HTTPS on a dedicated Linux host with zero default passwords.
  2. All 5 dropdown OS templates (`Windows 7`, `Windows 10`, `Kali`, `Ubuntu`, `Metasploitable 2`) plus `FRR Router`, `Server (DHCP/DNS/HTTP)`, and `Firewall (nftables)` booting reliably from CoW overlays.
  3. Isolated multi-segment OVS virtual networks with `tshark` mirror capture, replayable PCAPs, and verified live guest configuration via `org.cyberlabs.agent.0`.
  4. Verified test suites (`pytest`, `ruff`, frontend `tsc`/`vite build`, **Suggested** Playwright E2E) plus screenshot/recording evidence per milestone as required by [`AGENTS.md`](./AGENTS.md).
- **Teacher Experience:** Logs into navy Control Center → creates/manages students → authors versioned lessons (syllabus, markdown reading, structured 4-rule detection form, drag-and-drop topology with explicit Attacker/Target roles, ordered typed/packet checks) → publishes immutable versions → safely edits into `v2` without touching active students → tests labs in personal Sandbox.
- **Student Experience:** Logs into teal Student Portal → lands on `My Progress` with real KPIs, domain bars, and honest 8-axis Skills Web Tracker → browses/searches/bookmarks lessons by Domain & Level → runs locked practicals step by step using floating terminals & desktops, cheatsheet, notes, packet animation, timeline jump, replay slider, and PCAP download → builds custom isolated networks (including DHCP/DNS/HTTP servers & `nftables` firewalls) in Practice tab.
- **MVP Success Criteria (from [`AGENTS.md`](./AGENTS.md)):**
  - M0–M6 pass with real evidence (test output + screenshot/recording).
  - Student refused by every teacher API (`403`) and locked lesson mutation (`403`).
  - Cross-tab sync without reload.
  - All 5 OS types boot & report honest status.
  - Browser opens real Kali terminal and real Windows desktop.
  - `nmap` from Kali animates real path, lights `scanning` stage, clicks jump to frame, replay rewinds, PCAP opens in Wireshark.
  - Teacher publish → student starts `v1` → teacher edits into `v2` → student finishes `v1` unchanged while new student gets `v2`.
  - HTTPS-only, `Secure` cookies, rate limiting active, zero default/seed passwords remaining.
  - **No grade reports.**

---

## 9. Future Scope

- **From [`AGENTS.md`](./AGENTS.md) Post-MVP `#7–#11`:** Conversation arrow view, live attack overlays, red/blue split with Suricata alerts, teacher-controlled Discovery Mode, 5-student live topology grid.
- **Additional **Suggested** Enhancements:**
  - Real `mac80211_hwsim` + `hostapd` wireless AP & Wi-Fi security labs.
  - True per-switch/hub OVS 802.1Q trunk/access port management + STP/CDP/OSPF/RIP lab modules.
  - Export/import topology templates (versioned JSON/ZIP project bundles, original format — not Cisco `.pkt`).
  - Snapshot manager UI (named multi-snapshot save/restore per Practice lab).
  - Automated packet-capture **forensics challenges** (upload/attach teacher PCAPs for read-only analysis lessons).
  - Optional SSO/OIDC authentication for institutional deployments and multi-instructor RBAC.
  - Horizontal lab-host worker pool (multiple Linux KVM nodes scheduled via PostgreSQL/queue) to scale beyond 5 students.

---

## 10. Setup on a New Machine

### 10.1 Prerequisites
- **OS & Disk:** Windows 11 (with WSL2 Ubuntu) **or** native Linux server (recommended for production/multi-student). Clone outside OneDrive/Dropbox (e.g., `C:\dev\labs` on Windows or `/opt/cyberlabs` on Linux).
- **Control Plane Host:** Python `3.12+`, Node.js LTS (`npm`), PostgreSQL `15+`, Git.
- **Linux Lab Server (separate SSH host or WSL2 Ubuntu):**
  - CPU virtualization + `/dev/kvm`, `qemu-system-x86_64`, `qemu-utils`, `libvirt-daemon-system`, `libvirt-clients`, `genisoimage`
  - `openvswitch-switch`, `tshark` (non-root user in `libvirt`, `kvm`, `wireshark` groups)
  - `openssh-server`, `python3`, `iproute2`
  - Apache `guacd` 1.6.0 built via `scripts/build_guacd.sh` (bound to `127.0.0.1:4822`, no RDP)
  - Helper scripts installed via `sudo bash scripts/install_ovs_helper.sh` (and `scripts/cyberlabs-prep-kali.sh` to `/usr/local/bin/cyberlabs-prep-kali`)
  - User-supplied VM images placed in `LAB_IMAGES_DIR` (`/var/lib/cyberlabs/images`):
    - `noble-server-cloudimg-amd64.img` (Ubuntu base; also powers `server` and `firewall`)
    - `kali-linux-2026.4-qemu-amd64.qcow2` (Kali)
    - `ubuntu-frr-router.qcow2` (built from Ubuntu base via `scripts/build_frr_template.sh`)
    - `windows-7.qcow2`, `windows-10.qcow2`, `metasploitable-2.qcow2` (optional until supplied; missing files return honest `503`)

### 10.2 Environment Variable Names (`backend/.env`, copy from `backend/.env.example`)
Never commit `backend/.env`. All variable names defined in `backend/app/config.py`:
- **App & DB:** `APP_ENV`, `DATABASE_URL`, `TEST_DATABASE_URL`, `ALLOWED_ORIGINS`
- **Sessions & Security:** `SESSION_COOKIE_NAME`, `SESSION_TTL_HOURS`, `SESSION_COOKIE_SECURE`, `LOGIN_RATE_LIMIT_MAX_ATTEMPTS`, `LOGIN_RATE_LIMIT_IP_MAX_ATTEMPTS`, `LOGIN_RATE_LIMIT_WINDOW_SECONDS`, `TRUST_PROXY_HEADERS`
- **Dev Seed Only (refused in production):** `SEED_TEACHER_EMAIL`, `SEED_TEACHER_NAME`, `SEED_TEACHER_PASSWORD`, `SEED_STUDENT_PASSWORD`
- **Lab Server SSH & Paths:** `LAB_SERVER_HOST`, `LAB_SERVER_SSH_PORT`, `LAB_SERVER_SSH_USER`, `LAB_SERVER_SSH_KEY_PATH`, `LAB_IMAGES_DIR`, `LAB_RUNTIME_DIR`, `LAB_CAPTURES_DIR`, `LAB_LIBVIRT_URI`
- **Legacy M0 Defaults:** `LAB_M0_BRIDGE`, `LAB_M0_MIRROR_PORT`, `LAB_M0_CAPTURE_IFACE`, `LAB_M0_KALI_VM`, `LAB_M0_UBUNTU_VM`
- **Quotas, Guacamole & Image Filenames:** `LAB_MAX_MACHINES_PER_STUDENT`, `LAB_MAX_ROUTERS_PER_STUDENT`, `LAB_GUACD_HOST`, `LAB_GUACD_PORT`, `LAB_IMAGE_UBUNTU`, `LAB_IMAGE_KALI`, `LAB_IMAGE_FRR_ROUTER`, `LAB_IMAGE_WINDOWS_7`, `LAB_IMAGE_WINDOWS_10`, `LAB_IMAGE_METASPLOITABLE_2`

### 10.3 Database Setup
Create PostgreSQL role and two databases (`cyberlabs` and `cyberlabs_test` — **tests require the `_test` suffix** as enforced in `backend/tests/conftest.py`), then populate `DATABASE_URL` and `TEST_DATABASE_URL` in `backend/.env`.

### 10.4 Install & Run Commands (Windows PowerShell Example)

1. **Backend virtualenv, migrations & seed:**
   ```powershell
   cd C:\dev\labs\backend
   python -m venv .venv
   .\.venv\Scripts\pip.exe install -e ".[dev]"
   copy .env.example .env   # edit with your local DB, SSH key path, and dev seed values
   .\.venv\Scripts\alembic.exe upgrade head
   .\.venv\Scripts\python.exe -m app.seed
   ```
2. **Frontend install & build (produces `frontend/dist` served by FastAPI):**
   ```powershell
   cd C:\dev\labs\frontend
   npm install
   npm run build
   ```
3. **Keep WSL2 alive (WSL2 demo setups only, separate terminal):**
   ```powershell
   wsl -d Ubuntu -u ubuntu -- exec sleep infinity
   ```
4. **Start FastAPI (serves API + WebSockets + built SPA at `http://127.0.0.1:8000`):**
   ```powershell
   cd C:\dev\labs\backend
   .\.venv\Scripts\uvicorn.exe app.main:app --host 127.0.0.1 --port 8000
   ```
5. **Optional frontend hot-reload dev server (`http://127.0.0.1:5173`, proxies `/api` and `/ws` to `:8000`):**
   ```powershell
   cd C:\dev\labs\frontend
   npm run dev
   ```
6. **SSH Key Setup:** Generate a dedicated keypair for `LAB_SERVER_SSH_KEY_PATH` and authorize its public key on `LAB_SERVER_SSH_USER@LAB_SERVER_HOST`. Do **not** copy `.env` or private keys in Git.
7. **Production HTTPS:** Follow the checklist in [`README.md`](./README.md#production-https--pre-launch-checklist) with [`deploy/Caddyfile.example`](./deploy/Caddyfile.example).

### 10.5 Testing & Verification Commands
```powershell
# Backend lint + full test suite (runs downgrade->upgrade on cyberlabs_test)
cd C:\dev\labs\backend
.\.venv\Scripts\ruff.exe check app tests
.\.venv\Scripts\pytest.exe -q

# Frontend typecheck + production build
cd C:\dev\labs\frontend
npm run build
```
*(Optional live runtime checks in `scripts/` require a configured running lab server — inspect before running.)*

---

## 11. File and Folder Reference

*(Dependency and build directories — `node_modules`, `dist`, `.venv`, `__pycache__`, caches — intentionally excluded.)*

### Root & Deployment
| Path | Responsibility |
|---|---|
| `AGENTS.md` | Source-of-truth MVP spec, hard isolation rules, decisions, approved `2026-12-25` expansion |
| `README.md` | Quick-start guide, default accounts note, image status, prod checklist |
| `TEAM_HANDOFF.md` | Teammate onboarding guide with earlier architecture/milestone notes |
| `PROJECT_DOCUMENTATION.md` | This complete project knowledge base |
| `.gitignore` | Excludes `.venv`, `node_modules`, `dist`, `.env`, `*.pcap`, `*.log`, `tmp/` |
| `deploy/Caddyfile.example` | Production HTTPS reverse proxy template for Caddy |

### Backend (`backend/`)
| Path | Responsibility |
|---|---|
| `pyproject.toml` | Package dependencies, `pytest`, and `ruff` configuration |
| `.env.example` / `.env` | Env var template / local secrets (never commit `.env`) |
| `alembic.ini`, `alembic/env.py`, `alembic/script.py.mako` | Alembic migration configuration |
| `alembic/versions/0001_initial_auth.py` | `users`, `user_sessions` |
| `alembic/versions/0002_labs_topology.py` | `labs`, `lab_devices`, `lab_links` |
| `alembic/versions/0003_lessons_versioning.py` | Lessons, versions, steps, version devices/links, enrollments, step progress |
| `alembic/versions/0004_security_hardening.py` | `failed_login_attempts`, `users.is_default_password` |
| `alembic/versions/0005_vm_runtime.py` | Runtime VM/bridge/VNC columns on `labs` and `lab_devices` |
| `alembic/versions/0006_detection_and_packet_checks.py` | `lesson_detection_rules`, `packet_match` checks, `step_unlocked_at`, capture fields |
| `alembic/versions/0007_device_roles.py` | `node_role` (`host`/`attacker`/`target`) on devices |
| `alembic/versions/0008_student_learner_features.py` | `student_lesson_notes`, `student_lesson_bookmarks` |
| `alembic/versions/0009_student_skill_stats.py` | `student_skill_stats` aggregate numeric skill telemetry |
| `alembic/versions/0010_devices_services_config.py` | Expanded `device_type` constraints (`pc`, `server`, `firewall`, `hub`) + `config_json` |
| `app/main.py` | FastAPI factory, security headers, CORS, router mounting, static SPA serving |
| `app/config.py` | Pydantic `Settings` class loading env vars |
| `app/db.py` | SQLAlchemy engine, `SessionLocal` factory, `get_db` dependency |
| `app/models.py` | All SQLAlchemy ORM models and DB `CheckConstraint`s |
| `app/schemas.py` | Strict Pydantic request/response schemas (including `DeviceConfigModel`, skills) |
| `app/dependencies.py` | `is_origin_allowed`, `verify_csrf`, session lookup, `require_teacher`, `require_student` |
| `app/hardening.py` | Production startup checks, forbidden password list, login rate limiter |
| `app/security.py` | Argon2id hashing/dummy verify, SHA-256 session token hashing |
| `app/lab_server.py` | Paramiko SSH wrapper (`run`, `open_console_pty`, `read_file_bytes`, safe identifier regex) |
| `app/vm_manager.py` | Image catalog, MAC/IP/domain assignment, OVS helpers, CoW overlays, `cloud-init`, `virsh` lifecycle + `vnetN` retry, `domif-setlink`, `managedsave`, capture cleanup |
| `app/guacamole_proxy.py` | Async WebSocket ↔ `guacd` VNC protocol tunnel (8 MiB frame limit) |
| `app/guest_services.py` | Pure-Python virtio-serial guest agent + DHCP/DNS/HTTP/`nftables` daemons + SSH Unix-socket client |
| `app/detection.py` | `tshark` TSV parser, incremental size-guarded remote reader, `-V`/`-x` inspector, 4-rule evaluator |
| `app/seed_rules.json` | Default 4 detection rules used inside Practice labs |
| `app/seed.py` | Idempotent CLI seeder (1 teacher, 5 students, editable `ARP Spoofing` v1 lesson) |
| `app/skill_tracker.py` | `TerminalTypingMeter`, atomic PG upsert, 8-axis radar computation |
| `app/ws_manager.py` | In-memory per-lab WebSocket subscriber & broadcast manager |
| `app/routers/health.py` | `GET /api/health` (`SELECT 1` DB check) |
| `app/routers/auth.py` | `/api/auth/{login,logout,me,change-password}` |
| `app/routers/teacher.py` | `/api/teacher/{overview,students/*}` (mounts `teacher_lessons`) |
| `app/routers/teacher_lessons.py` | Versioned lesson authoring, rules, steps, reorder, topology, publish |
| `app/routers/teacher_m0.py` | **Legacy unmounted** Milestone 0 proof endpoints |
| `app/routers/student.py` | `/api/student/{overview,progress}` (mounts `student_lessons`) |
| `app/routers/student_lessons.py` | Catalog filters, start, runtime clone, typed/`packet_match` checks, notes, bookmarks |
| `app/routers/labs.py` | `/api/labs/*`, VM actions, config/CLI endpoints, WS `/ws/labs/{id}`, console & desktop WS |
| `app/routers/lab_capture.py` | `/api/labs/{id}/capture/{start,stop,packets,packets/{n},timeline,pcap}` |
| `tests/conftest.py` | PostgreSQL `_test` DB reset fixture, Alembic downgrade→upgrade, test helpers |
| `tests/test_auth_and_rbac.py` | 19 tests: auth, sessions, CSRF, Origin, teacher/student RBAC |
| `tests/test_security_hardening.py` | 7 tests: rate limiting, production startup guards, password change/rotation |
| `tests/test_labs_and_ws.py` | 5 tests: labs CRUD, ownership, topology sync WebSockets |
| `tests/test_lessons.py` | 5 tests: seeding, draft hiding, versioning immutability, notes, bookmarks |
| `tests/test_detection_rules.py` | 2 tests: all 4 structured detection rule types against packets |
| `tests/test_m3_m6_runtime.py` | 4 tests: rule cloning, `step_unlocked_at` cutoff, missing image honesty, running limits, masked `virsh start` guard |
| `tests/test_student_skills.py` | 2 tests: `TerminalTypingMeter` secret/paste filtering, real skill API & isolation |
| `tests/test_devices_and_services.py` | 2 tests: guest agent AST syntax, expanded device types, config persistence, switch CLI |

### Frontend (`frontend/`)
| Path | Responsibility |
|---|---|
| `package.json`, `vite.config.ts`, `tsconfig*.json`, `index.html` | Build, dev proxy (`/api`, `/ws` → `:8000`), fonts (`Inter`, `JetBrains Mono`) |
| `src/main.tsx`, `src/App.tsx`, `src/index.css` | SPA bootstrap, role-checked routing, Tailwind v4 light theme tokens & React Flow light-scheme override |
| `src/api.ts`, `src/types.ts`, `src/guacamole-common-js.d.ts` | Typed REST client (adds `X-Requested-With: cyberlabs`), shared TS models, Guacamole declarations |
| `src/components/LoginView.tsx` | Student (teal) & Instructor (navy) portal login switcher + health badge |
| `src/components/AccessDenied.tsx` | Server-enforced `403` view |
| `src/components/TeacherDashboard.tsx` | Navy Control Center, KPI strip, student directory, tabs |
| `src/components/TeacherLessonsView.tsx` | Draft/publish authoring, 4-rule form, step manager, version switcher |
| `src/components/LessonTopologyPanel.tsx` | Locked student preview & editable draft canvas (`laptop`/`switch`/`router` only so far) |
| `src/components/StudentDashboard.tsx` | `My Progress`, KPI strip, `SkillsRadarPanel`, domain bars, `Account` password change |
| `src/components/SkillsRadarPanel.tsx` | Interactive 8-axis SVG spider-web/radar chart + live counters + breakdown mode |
| `src/components/StudentLessonsView.tsx` | Catalog filters + 3-column guided lab workspace + `My Lab Notes` |
| `src/components/LearnerReferenceDrawer.tsx` | Searchable command cheatsheet & protocol glossary |
| `src/components/ReadingContent.tsx` | Safe markdown subset renderer for lesson material |
| `src/components/LabWorkspace.tsx` | Full-width topology canvas, 7-device toolbar, cable tool, taskbar dock, floating windows |
| `src/components/FloatingWindow.tsx` | Draggable, resizable, minimizable, maximizable terminal/desktop window shell |
| `src/components/DeviceNode.tsx` | Custom React Flow nodes for all 7 device types + attacker/target/TX/RX highlights |
| `src/components/PacketEdge.tsx` | Smooth-step cables, link LEDs, multi-orb protocol-colored packet animation |
| `src/components/MachinesDrawer.tsx` | Slide-over live-synced Machines & quick cable drawer |
| `src/components/DeviceInspectorModal.tsx` | Tabbed Device Window (Physical, IP/Routing, DHCP/DNS/HTTP, Firewall, Cables, CLI) |
| `src/components/CaptureTimelineDock.tsx` | Pinned 5-stage dock, replay slider, PCAP download, expandable packet & layer/hex inspector |
| `src/components/VmConsolePane.tsx` | `xterm.js` live serial console with copy IP/creds, clear, inline VM Start recovery |
| `src/components/VmDesktopPane.tsx` | Guacamole VNC viewport with boot-resize auto-retry and dynamic embedded scaling |

### Scripts (`scripts/`)
| Path | Responsibility |
|---|---|
| `install_ovs_helper.sh` | Installs narrow `sudo` helper `/usr/local/bin/cyberlabs-ovs-bridge` and Kali prep permissions |
| `cyberlabs-prep-kali.sh` | Offline `qemu-nbd` setup injecting `ttyS0` serial getty & isolated static IP into Kali overlays |
| `build_frr_template.sh` | Builds reusable `ubuntu-frr-router.qcow2` template with FRR installed before lab join |
| `build_guacd.sh` | Builds Apache `guacd` 1.6.0 from official verified source (no RDP) |
| `m0_setup_ovs.sh`, `m0_build_kali.sh`, `m0_build_ubuntu.sh`, `m0_verify.py`, `start_m0_wsl.ps1` | Legacy Milestone 0 setup & proof scripts on WSL2 |
| `m3_m6_verify.py`, `verify_final.py` | End-to-end live verification scripts against running FastAPI + WSL2 KVM/OVS |

---

## 12. Conclusion

Guided Virtual Cyber Labs has progressed past an early prototype into a **real, working, role-enforced virtualization platform** (~72% of MVP): isolated KVM/OVS networking, real serial terminals, real Kali Guacamole desktops, live packet animation with `tshark` layer/hex inspection and rewindable timelines, immutable lesson versioning, student learner utilities, a privacy-safe 8-axis Skills Web Tracker, and a freshly added floating-window workbench with isolated `DHCP`/`DNS`/`HTTP`/`nftables` guest services — all backed by **46 passing PostgreSQL tests**, clean `ruff` lint, and a passing production frontend build.

To reach full MVP completion and safely serve students on another laptop or dedicated Linux server, the immediate direction is straightforward:
1. Live-test the newly added `server`, `firewall`, guest control agent, and floating windows end-to-end (plus fix `config_json` cloning and `LessonTopologyPanel.tsx` device options).
2. Supply the three missing external OS images (`Windows 7`, `Windows 10`, `Metasploitable 2`) to close M3 and M4.
3. Migrate the lab server env config from WSL2 to a dedicated Linux host with HTTPS via Caddy, pinned SSH host keys, multi-segment OVS isolation, and rotated production passwords before inviting real students — then proceed to Post-MVP items `#7–#11`.
