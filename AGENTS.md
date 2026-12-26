# Guided Virtual Cyber Labs: MVP spec

A browser-based cyber lab that teaches network security, ethical hacking, pentesting and forensics, from basic to advanced. This file is the source of truth. If a request or your plan conflicts with it, stop and ask.

## Requirements (all required in the MVP)

### R1. Terminal and attack visualization
- A terminal in the browser (like HTB Pwnbox), beside the topology, that really runs the practical's commands. Machines with a GUI also open as a desktop.
- A Packet Tracer-style topology view with our own name, icons and design. No Cisco assets.
- It shows how an attack is going: live packets move along the actual path, and attacker and target are highlighted.
- A stage timeline along the bottom (recon, scanning, exploitation, privilege escalation, post-exploitation). Clicking a stage jumps the topology to that moment.
- Packets are captured. Clicking one shows its layers and bytes. A replay slider rewinds an incident, so students can work out which machine was hit first. Captures download as PCAP.

### R2. Sync
- One backend inventory drives both the topology view and the Machines slide panel.
- Adding, removing or changing a machine updates both without a reload.

### R3. Separate teacher and student logins
Teacher:
- Provides the syllabus, the lab network and the activities (ordered steps with reading material).
- Publishes lessons. A published lesson does not change while students are in it. Edits create a new version.

Student:
- Reads the syllabus and material and performs the activity step by step. Steps unlock in order.
- Cannot edit the activity, or add or remove machines, inside a lesson.
- Has a Practice tab to build and run their own network. Practice never affects lessons.

Enforce all of this on the server.

### R4. Adding a laptop
Always ask which machine, from a dropdown: Windows 7, Windows 10, Kali, Ubuntu, Metasploitable 2. Create a real VM of that type.

### R5. Learning path
Every lesson has a domain (Network Security, Ethical Hacking, Pentesting, Forensics) and a level (Basic, Intermediate, Advanced). Students browse by both.

## After the MVP (do not start until milestones 0 to 6 pass)

| # | Build | Passes when |
|---|---|---|
| 7 | Conversation view: packets as arrows between two hosts | A full TCP handshake and a half-open scan look clearly different |
| 8 | Attack overlays: target ports light up during a scan, login counter for brute force, thicker and hotter links during a flood | Each overlay reacts to real lab traffic |
| 9 | Red/blue split: attacker commands on one side, Suricata alerts on the other. Adds a firewall device (Linux with nftables) | A student's firewall rule visibly stops the attack traffic |
| 10 | Discovery mode, switched on per lesson by the teacher: hosts stay hidden in the topology and Machines panel until the student's scan finds them | A host appears only after it answers that student's scan |
| 11 | Teacher grid of small live topologies showing each student's current step | Five students' steps update live |

Do not build grade reports.

## Stack
React, TypeScript, React Flow, xterm.js, Apache Guacamole, FastAPI, PostgreSQL, KVM/libvirt on one Linux server, Open vSwitch with port mirroring, tshark. Devices: laptop, switch, router. Target: 5 students at once.

## Rules
- Never fake VMs, terminal output or packets. If something cannot work on this host, stop and tell me.
- I supply the VM images in a configured folder. Do not download images yourself.
- Lab networks are isolated: no route to the internet, host, LAN or another student's lab. Never attach a lab bridge to a physical network card.
- Run attack commands only inside lab VMs.
- Ask before any command that needs sudo or changes the host's network.
- A step is done only when its check passes (a typed flag or answer, or a matching captured packet).
- Stage timeline entries come from detection rules defined in each lesson.
- Before any student uses the server, the app runs over HTTPS only with Secure cookies, failed logins are rate limited, and no seeded or default password still works. Milestone 6 does not pass without these.

## Milestones (one at a time, stop after each)

| # | Build | Passes when |
|---|---|---|
| 0 | Proof of the hard parts | Kali and Ubuntu VMs on an isolated switch, browser terminal works, a real ping is captured and shown |
| 1 | Logins and roles | A student account is refused by every teacher API |
| 2 | Topology and Machines panel (R2) | A change in one browser tab appears in another without reload |
| 3 | VMs from the dropdown (R4) | All five types boot and report status |
| 4 | Terminal and desktop | A student opens a Kali terminal and a Windows desktop in the browser |
| 5 | Capture, animation, timeline, replay (R1) | An nmap scan from Kali animates the real path, the timeline shows "scanning" and clicking it jumps there, the replay slider rewinds, the PCAP opens in Wireshark |
| 6 | Lessons, locking, Practice tab (R3, R5) | Teacher publishes, student completes, a teacher edit creates a new version without changing the running lesson |

Include one sample lesson, editable by the teacher: ARP spoofing (Network Security, Basic).

## Decisions
- **Runtime and build order**: For the demo, run the lab server in **Ubuntu inside WSL2** on this Windows 11 Home laptop (16 GB RAM), accessed via SSH (`127.0.0.1`, never exposed outside this laptop). Plan to move to a paid cloud Linux server later, so keep the server address, SSH port/user, image folder, and runtime paths configurable via environment variables. Milestones 1 and 2, the non-VM parts of Milestone 6 (syllabus, lessons with reading material, ordered steps, locked lesson lab networks, publishing with versions, typed-answer checks, domain/level browsing, and the editable ARP spoofing sample lesson), and the non-VM pre-launch security items (PostgreSQL-backed failed-login rate limiting, production mode enabling `Secure` cookies, and production startup refusal while any account still has a seeded or default password) are already built. Local development stays on HTTP with seeded accounts. Leave HTTPS deployment, packet checks, detection rule forms, and Milestone 6's final pass criteria for later. Complete Milestone 0 on WSL2 Ubuntu before starting Milestone 3 or anything after it.
- **VM images**: Store all VM images in a configured folder on the Linux lab server (WSL2 Ubuntu for the demo; cloud Linux server later), not in the project repo. Windows 7, Windows 10, and Metasploitable 2 will be supplied before Milestone 3; Milestone 3 does not pass until all five VM types boot.
- **Router device**: Use a small Linux + FRR router VM (not a network namespace), built as a template from the user's supplied Ubuntu image with FRR installed before joining any lab network. Include the router device in the topology model/UI from Milestone 2, and boot it for real in Milestone 3.
- **Detection rules**: Store structured JSON rules created by teachers through a form (not raw JSON). Support only four rule types for now: (1) protocol/port match, (2) count within a time window, (3) one IP claimed by two MACs (ARP), and (4) payload match on unencrypted traffic. Keep raw PCAPs on disk indexed by tshark, and test each rule type against a saved PCAP.
- **Laptop creation (M2 / M3)**: In M2, adding a laptop asks which OS from the dropdown and saves the choice. M3 creates the real VM.
- **Detection rule seed and form (M5 / M6)**: In M5, load detection rules from a seed file for testing. M6 adds the teacher's rule form.
- **Lesson lab network authoring (M6)**: The teacher builds each lesson's lab network on the canvas, saved with the lesson version.
- **Per-student VMs and limits**: Each student gets their own copy-on-write VMs from the templates, with a reset button. Limit: 3 machines plus 1 router running per student, configurable.
- **Accounts and signup**: No public signup. Seed one teacher and five test students; the teacher can add students.
- **Lesson locking and Practice authoring**: Inside a lesson, cables and devices are locked. Students can open consoles, configure inside machines, and restart or reset them. Switches and routers can be added in Practice and lesson authoring.
- **Consoles and desktops**: Linux terminals use the libvirt serial console, with VNC as fallback. Desktops use QEMU VNC through Guacamole, bound to localhost only. No RDP.
- **Stage timeline behavior**: Stages with no matching event stay dimmed. Clicking a stage jumps to its first matching packet.
- **Lesson versioning, step checks, and active labs**: Students on v1 finish v1; new starts get v2. Typed checks are exact after trimming spaces, with a teacher option to ignore case. Packet checks count only packets from that student's lab after the step unlocks. One running lab per student; starting another saves the first to disk and frees its RAM.
- **Firewall and discovery mode (post-MVP)**: The firewall is an Ubuntu + nftables VM. In discovery mode, the student's own machine and gateway are visible; other hosts are hidden.
- **Expanded workspace, devices, services & live config (user-approved 2026-12-25)**:
  - **Floating windows**: Terminals and GUI desktops open as separate draggable, resizable, minimizable floating windows over the full-width topology canvas (replacing the fixed left split-pane).
  - **Expanded device types**: `laptop`, `pc`, `server`, `firewall`, `switch`, `router`, `hub`. `pc` reuses the real OS VM dropdown; `server` and `firewall` boot real Ubuntu Server VMs from the existing image; `hub` is an L2 broadcast node on the isolated bridge.
  - **Isolated lab services (no internet)**: `server` runs real Python-based **DHCP** (UDP/67), local-only **DNS** (UDP/53, `.lab` records only, zero upstream forwarding), and **HTTP** (TCP/80) inside the isolated OVS bridge. `firewall` runs real **`nftables`** filtering rules. Strict isolation rules remain unchanged: **never route lab bridges to the internet, host, or LAN**.
  - **Live configuration channel**: Ubuntu/Server/Firewall/Router VMs expose a private virtio-serial control socket (`org.cyberlabs.agent.0`, no host IP/network route) so GUI settings (IP/subnet/gateway, static routes, DHCP pools, DNS records, HTTP page, nftables rules) apply directly inside the running VM without disrupting `ttyS0` student terminals.
- **Local tooling and commits**: Install Python, Node.js LTS, PostgreSQL, and Git from official installers, outside the project folder. Ask before each install. Commit after each milestone.

## Definition of done
The MVP is done when milestones 0 to 6 pass. For every milestone, show evidence: test output plus a screenshot or browser recording.
