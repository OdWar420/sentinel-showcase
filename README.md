<p align="center"><img src="evidence/media/hero.jpg" alt="Illustration: documents flow into the Sentinel emblem and come out sorted into a hierarchy; AI agents share one memory with a single writer; a camera inside a house whose attempts to reach the cloud are blocked; a key and a secured chip; a low-poly mountain world with a sound wave" width="100%"></p>

# Sentinel: local-first AI, built and run on my own hardware

> **My role:** I am not a programmer by trade. I come up with the ideas, design the systems, set the
> rules, decide what "done" means and check that it holds. The code is written by AI coding agents,
> mainly Claude Code, working under those rules. This page shows what that way of working has
> produced, and how I make sure it is right.

Sentinel is the umbrella for what I build: AI that runs on my own machine, works on my own data,
and has to prove what it claims. Its headline product is **Sentinel Gatekeeper for Windows**, a
document AI that runs entirely on the user's PC. Underneath it sits the Sentinel platform, where
several AI agents share one memory under strict rules, on a Linux host I run myself.

Further down, under [Also built](#also-built-because-it-did-not-exist), are the other projects I have
led the same way, most of them public: a local-AI camera system that keeps cheap cameras off the internet, a
capability-secured operating system, hardware fixes, and UE5-AFP, a pipeline that turns written
ideas into Unreal Engine 5 content.

This repository describes **what** these systems do and **why** they are designed that way. It
contains no source code. Every number on the page is counted from the source and pinned to a
commit or a file hash ([how](#how-every-number-is-counted)).

### How I work with AI agents

I work as the architect and the orchestrator; AI coding agents do the programming. My part is
everything that decides what gets built and whether it is any good:

- **Architecture and boundaries:** which component may do what, which data the products may send
  out (none), and where agents are stopped (they get tools, never credentials).
- **Requirements and acceptance:** what "done" means for each module, written down before it is
  built, and checked against a checklist before I approve it.
- **Verification:** tests, CI on my own runners, and measurements against known answers. Nothing
  counts as working because an agent says so.
- **Ideas and problem-solving:** when something fails, I dig into why together with the agents and decide how to fix it,
  usually by changing the rule or the test, so the same mistake cannot happen again.
- **Decisions an agent may not take:** deleting data, publishing anything, or changing what the
  product promises all wait for my explicit yes.

### ▶ The 117-second tour

**[Watch the tour on YouTube](https://youtu.be/MixjrlB-G7k)** (unlisted) or **[as an MP4 in this repository](evidence/media/sentinel-tour.mp4)**: Gatekeeper, the proof
test, the platform, BigEye, AXIOM, the smaller tools and UE5-AFP, narrated in the order of this
page. The narration and the music were generated locally by UE5-AFP's own Audio Factory module
(details under [Media credits](#media-credits)).

---

## Sentinel Gatekeeper for Windows

Gatekeeper sorts a person's documents into the types they define, on their own PC, with no cloud
service involved. It started as the classifier inside the Sentinel platform (below) and was
ported to Windows as a standalone product.

- **The user decides the structure.** They build the hierarchy of document types themselves and
  give a few examples of each. Gatekeeper never invents the categories.
- **It reads and understands the rest.** Documents are turned into meaning vectors by a local
  embedding model, sorted, and can be found by meaning, not just by words in the file name.
- **"Certain" is a measured promise.** Gatekeeper only marks a document as certain when that
  verdict has been shown to be right at least 95 % of the time. Everything else is a suggestion
  for a person to confirm, and those answers make it better.
- **Nothing leaves the machine.** The models, the index and the documents stay on the PC.

| You build the hierarchy by hand | Then you find documents by meaning |
|---|---|
| ![Building the hierarchy in Gatekeeper](evidence/media/gatekeeper-build-hierarchy.gif) | ![Searching by meaning in Gatekeeper](evidence/media/gatekeeper-search-by-meaning.gif) |

Full demo with narration (unlisted video): **https://youtu.be/ghmODS95XFI**

### Proof test

A promise like "certain means right" has to be tested against data where the right answer is
known, so I tested it against a public answer key: 5,824 Norwegian government documents in
15 document types, where the type is set by the ministries themselves. Near-duplicates
were removed before the documents were split into examples and test set (seed `20261113`), so
the product could not score by recognising near-copies, and the whole run went through the real
product, not a shortcut around it.

| Setting | Test documents | Right overall | Marked "certain" | Right when "certain" |
|---|---|---|---|---|
| 20 examples per type | 1,607 | 80.8 % (1,299) | 19.9 % (319) | **99.1 %** (316 of 319) |
| 30 examples per type | 1,607 | 81.0 % (1,302) | 25.8 % (415) | **98.8 %** (410 of 415) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="evidence/charts/proof-per-type-dark.svg">
  <img alt="Bar chart: share sorted right per document type, 20 examples per type" src="evidence/charts/proof-per-type-light.svg">
</picture>

<details><summary>Table view of the chart</summary>

| Type | Test docs | Right (20 ex.) | Certain | Right when certain |
|---|---|---|---|---|
| Offisielt fra statsråd | 108 | 100.0 % | 87 | 87 of 87 |
| Svar til Stortinget | 112 | 98.2 % | 36 | 36 of 36 |
| Konsesjon | 109 | 97.2 % | 12 | 12 of 12 |
| Kalenderhendelse | 99 | 96.0 % | 43 | 43 of 43 |
| Tale | 108 | 95.4 % | 27 | 27 of 27 |
| Tolkningsuttalelse | 107 | 94.4 % | 15 | 15 of 15 |
| Høring | 101 | 92.1 % | 40 | 40 of 40 |
| Forskrift | 106 | 91.5 % | 17 | 17 of 17 |
| Rapport | 108 | 90.7 % | 15 | 15 of 15 |
| Kongelig resolusjon | 104 | 80.8 % | 19 | 19 of 19 |
| Rundskriv | 105 | 79.0 % | 2 | 2 of 2 |
| Brosjyre og veiledning | 106 | 63.2 % | 1 | 1 of 1 |
| Pressemelding | 112 | 51.8 % | 4 | 1 of 4 |
| Nyhet | 111 | 44.1 % | 0 | 0 of 0 |
| Brev | 111 | 42.3 % | 1 | 1 of 1 |
</details>

What this does and does not show: it works on Norwegian public-sector text; it does not prove
the result for every kind of office archive. "Certain" is meant to be rare and reliable: one
document in four or five, right about 99 % of the time, above the 95 % it promises. The weak
types (news versus press release, letters) are real weaknesses, and they are shown here on
purpose. A separate simulator had to agree with the product's numbers, and it did. The test also
found real problems (for example, one round of checks was too small ever to reach "certain"),
and I put those back into the product plan as findings.

---

## The Sentinel platform

The platform is where the agents that help me build and run all of this work. I designed it
around one idea: AI agents are useful, but they are not trusted by default.

- **Shared memory for many agents.** Different AI agents (commercial and open-source) read from
  the same long-term memory: rules, project facts, past incidents and decisions. A new session
  starts with the context that matters instead of a blank page.
- **One writer.** Agents can read the memory, but only one service may write to it. Every new
  entry is validated and stamped with its author and a traceable address before it is stored.
- **Local retrieval (RAG).** Recall is semantic search over the memory, with an embedding model
  that runs on the local GPU.
- **Tools over a standard protocol.** Agents act through MCP (Model Context Protocol) servers that
  I designed and had the agents build: memory, document classification, code intelligence, secret scanning, screen capture,
  device control and security operations.
- **Security monitoring that agents can operate.** A security centre with intrusion detection,
  antivirus, file-integrity checks, honeypots and forensics is exposed as tools, so an agent can
  investigate an alert. Irreversible actions need my approval.
- **Coordination.** Agents announce what they are working on and take short leases on shared
  resources, so two agents do not edit the same thing at once.
- **A guard in front of everything.** Agents get tools, not credentials. Direct database access
  and reading secret files are blocked.

The memory, retrieval, classification and security monitoring run locally. The coding agents
themselves mostly use commercial models.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="evidence/charts/architecture-dark.svg">
  <img alt="Architecture: agents behind a policy guard use MCP tool servers; only the write gatekeeper writes to the shared memory; local embedding and reranker models; security monitoring" src="evidence/charts/architecture-light.svg">
</picture>

**Why it is shaped this way**

- **Single writer.** If several agents of different quality could write to one memory freely,
  it would collect duplicates, contradictions and half-true summaries. One write path gives one
  place to validate, one audit trail and one place to fix mistakes.
- **Read-only agents behind a guard.** An agent that can reach the database directly can also
  damage it or read secrets.
- **Local models for the data path.** Embedding, search and classification stay local, so the
  data is never sent to a cloud service, and the memory and document tools keep working without
  an internet connection.
- **Small, separate tool servers.** Each server does one job and can be tested, restarted or
  replaced without touching the others.

A simplified view of the write path (pseudocode, not the real implementation):

```text
agent proposes entry
  -> gatekeeper checks format and required fields
  -> gatekeeper stamps it with its author and a traceable address
  -> stored, with the time it was written
  -> anything else trying to write directly is refused
```

<details><summary>Tools per server (counted)</summary>

| Server | Tools |
|---|---|
| security centre | 76 |
| code intelligence | 27 |
| shared memory | 22 |
| document gatekeeper | 10 |
| screen capture | 5 |
| conversation archive | 4 |
| secret scanning | 4 |

In use but not yet committed, so not counted above: camera control (10 tools), TV control (14 tools).
</details>

---

## Runs on Linux, in containers

I run the platform on Ubuntu 26.04.1 LTS (under WSL2 on my workstation) and operate it like a small server:

- **18 containers running**, 9 of them with a Docker health check that
  reports healthy: the shared memory's database, sandboxed workspaces for agents, a self-hosted
  git server, a container registry and more.
- **18 scheduled jobs that I set up as systemd timers (18 active):** self-checks of the
  shared memory, nightly maintenance, backups and watchdogs.
- **Security services:** intrusion detection, antivirus with signature updates, and fail2ban,
  all running as system services (4 of 4 active at collection time).
- **2 self-hosted CI runners** (Linux and Windows, 2 online) that build and test
  UE5-AFP on every push.

---

## How every number is counted

Every number on this page is read from [`evidence/numbers.json`](evidence/numbers.json). That file
was written by a collector script that counts from the live sources, not typed by hand. Lines and
tests are read from the files **as stored in the pinned commit**, so uncommitted work is never counted:

| Source | What was counted | Pinned to |
|---|---|---|
| Gatekeeper for Windows (git) | lines, tests, commits | commit `9c648e98b52e` |
| UE5-AFP Modular (git + CI API) | lines, tests, commits, CI runs | commit `ff1c0fdd298e` |
| UE5-AFP prototype (git) | commits | commit `f67b6604d53d` |
| Sentinel platform (git + shared memory) | Python lines, tests, tools, memory entries | commits `fc062d6f13d1`, `e39ee4b9a938`, `43b089c8f226` |
| The host (Docker, systemd, CI API) | containers, scheduled jobs, services, runners | live snapshot at collection time |
| Proof test (raw verdict files + answer key) | every proof-test figure | SHA-256 of the raw files (in the JSON) |
| Claude Code's own statistics screen | AI agent usage (days, sessions, tokens, models) | screenshots taken 2026-11-30, shown below |

Collected **2026-11-29 20:20:05 UTC**. Each entry in the JSON states its counting method. The repositories
are private, but I can give a reviewer read access to check any number against the pinned commit.

The proof-test figures were **recomputed from the raw verdict files and the answer key by an
independent script**, not taken from the product's own scorer, and the two agree exactly.

---

## By the numbers

These numbers measure what the agents have produced under my direction, counted from git. They
are not lines I typed myself.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="evidence/charts/commits-per-week-dark.svg">
  <img alt="Stacked bar chart: commits per week in three repositories" src="evidence/charts/commits-per-week-light.svg">
</picture>

**Sentinel Gatekeeper for Windows**

| | |
|---|---|
| Rust, lines (generated data tables excluded) | 67,947 |
| Rust tests | 232 |
| Commits since the project started on 2026-11-07 | 239 |

**Sentinel platform**

| | |
|---|---|
| Entries in the shared memory | 965 |
| Different AI agents that have written to it | 5 |
| MCP tool servers in the platform (committed) | 7 |
| Tools across those servers | 148 |
| Python, lines of code (memory, gatekeeper, security, tools) | 78,677 |
| Python test functions | 857 |

**UE5-AFP**

| | |
|---|---|
| Modular edition: modules done and approved (README status table) | 7 of 10 |
| Modular edition: Rust, lines | 237,685 |
| Modular edition: Rust tests | 1,966 |
| Modular edition: commits since 2026-11-16 | 388 |
| Modular edition: CI runs since 2026-11-16 (passed / failed / cancelled / other) | 304 (212 / 42 / 44 / 6) |
| Prototype: commits since 2026-05-17 | 1,080 |

**How much I work with AI agents** (Claude Code's built-in statistics, all time, read on 2026-11-30)

| | |
|---|---|
| Active days since late May 2026 | 134 of 194 |
| Sessions | 384 |
| Longest streak of consecutive days | 26 |
| Tokens written by the agent (output) | 317.8 million |
| Tokens processed in total (mostly cached context that is reused) | 96.4 billion |
| Busiest days | about 3 billion tokens in one day |
| Share of work on the strongest models (Opus 5.5 and Opus 4.8) | 79 % |
| Different models used | 46 |

This is my working day, not a hobby: the systems on this page were designed, specified and checked
in these sessions. Using many models side by side is also how I know in practice where the
strongest models are clearly better and where smaller ones fall short.

<details><summary>The statistics screens (screenshots)</summary>

![Claude Code statistics, overview: activity heatmap, 384 sessions, 134 of 194 active days, 96.4 billion tokens](evidence/media/claude-code-stats-overview.png)

![Claude Code statistics, models: tokens per day and the share per model](evidence/media/claude-code-stats-models.png)
</details>

**The host**

| | |
|---|---|
| Containers running (healthy by health check) | 18 (9) |
| Scheduled systemd jobs I set up (active) | 18 (18) |
| Self-hosted CI runners online | 2 of 2 |

**Hardware:** one workstation, one consumer GPU with 16 GB of memory.

<details><summary>Commits per week, table view</summary>

| ISO week | Prototype | Gatekeeper | Modular |
|---|---|---|---|
| 2026-W20 | 13 | 0 | 0 |
| 2026-W21 | 29 | 0 | 0 |
| 2026-W22 | 15 | 0 | 0 |
| 2026-W23 | 63 | 0 | 0 |
| 2026-W24 | 124 | 0 | 0 |
| 2026-W25 | 85 | 0 | 0 |
| 2026-W26 | 108 | 0 | 0 |
| 2026-W27 | 230 | 0 | 0 |
| 2026-W28 | 53 | 0 | 0 |
| 2026-W29 | 7 | 0 | 0 |
| 2026-W30 | 2 | 0 | 0 |
| 2026-W39 | 95 | 0 | 0 |
| 2026-W40 | 1 | 0 | 0 |
| 2026-W41 | 1 | 0 | 0 |
| 2026-W43 | 167 | 0 | 0 |
| 2026-W45 | 0 | 133 | 0 |
| 2026-W46 | 7 | 106 | 0 |
| 2026-W47 | 47 | 0 | 112 |
| 2026-W48 | 33 | 0 | 276 |
</details>

## Also built, because it did not exist

These are separate from Sentinel's core, made the same way: my idea and design, the agents'
code. Each one started with a problem I could not find a good answer to, or an idea I wanted to
test. All but UE5-AFP are public, so the code
and the full write-up are one click away.

### Sentinel BigEye: cheap Wi-Fi cameras, kept at home, with a local brain

<a href="https://github.com/sentinelarmory/bigeye-public"><img src="https://raw.githubusercontent.com/sentinelarmory/bigeye-public/main/media/banner.png" alt="Sentinel BigEye banner" width="100%"></a>

I bought cheap pan/tilt and battery cameras for my home and found that they only work through the
vendor's app and cloud, and that they try to reach that cloud every few seconds. So I started BigEye.
It puts them on a Wi-Fi network with no way out, answers
their cloud calls locally, and gives one page in the browser with live view, recording, motion and
person detection on the local GPU, and a live count of every attempt to call home. In one real
home (mine), on one day, three cameras made **33,464 attempts to reach their vendors; 0 bytes left
the house.** Old Android phones can serve as cameras, and the phone app reaches the house only through
the owner's own VPN.

It is the same thinking as Gatekeeper, applied to a network: local inference, no outbound data, and a
measured number instead of a promise. Python, Go and Java · **58 commits** ·
[github.com/sentinelarmory/bigeye-public](https://github.com/sentinelarmory/bigeye-public)

### AXIOM OS: a capability-secured operating system for RISC-V

<a href="https://github.com/OdWar420/axiom-public"><img src="evidence/media/axiom-boot-selftests.png" alt="Part of AXIOM's real boot log in QEMU: capability self-tests pass, then an untrusted plugin is refused out-of-bounds reads, writes, forged keys and use after revocation" width="100%"></a>

<sub>Part of AXIOM's real boot log (QEMU, RISC-V 64): the capability self-tests, then an untrusted plugin that is refused every access outside its key. The full boot and test recordings are in the repository.</sub>

AXIOM is a research operating system made from scratch to test an idea of mine: that no program
should have any authority unless it was handed an unforgeable key for it. Keys can be weakened but never strengthened,
revoked transitively, and sealed. It boots on emulated RISC-V 64 hardware through real firmware,
brings up four cores, and proves each property live. Twelve milestones, each delivered with its
own evidence: W^X memory, capability-gated system calls, zero-copy IPC where revocation survives
the transfer, a hardware deadline watchdog, capability-bounded DMA with durability across reboots,
and **machine-checked proofs (Verus) of the trust root's core invariants: 9 verified, 0 errors.**
It is a research prototype, not a production OS. ·
[github.com/OdWar420/axiom-public](https://github.com/OdWar420/axiom-public)

### Smaller tools, each fixing one real problem

Each of these fixes one concrete problem that I could not find an existing fix for.

| Project | The problem | What it does |
|---|---|---|
| [**Sentinel Warden**](https://github.com/sentinelarmory/sentinel-warden) (C, PowerShell, MIT, 23 commits) | After an ASUS update, Corsair iCUE could no longer control ASUS lighting, and iCUE has no Logitech or Razer support | Restores the ASUS priority, and adds iCUE device plugins for a Logitech mouse and a Razer keypad |
| [**Sentinel Greenhorn**](https://github.com/sentinelarmory/greenhorn) (one batch file) | Installing WSL on Windows is harder than it should be | A single file you double-click: it walks a beginner through installing WSL 2 step by step, continues by itself after a reboot, and has a `--dry-run` that changes nothing |
| [**YTLSBAT**](https://github.com/OdWar420/YTLSBAT) (Python) | No simple way to check a YouTube livestream chat for bot activity | Collects a live stream's chat and gives each account a suspicion score from message cadence, repetition and variety, with a command-line tool and a web view |
| [**DMQ Server Files**](https://github.com/OdWar420/DMQ-Server-files) (archive and catalog) | Almost 30 years of Quake / Deathmatch Classic community files, much of it gone from the internet | A catalog and a public copy of the files: 10,758 maps (8.6 GiB), every map, author and archive entry listed, and everything downloadable as a public dataset |

### UE5-AFP Modular: from a written idea to Unreal Engine 5 content

![UE5-AFP modules: Asset Factory, Kit Builder, UE Bridge, Terrain and World Editor](evidence/media/ue5afp-modules.gif)

My biggest side project: a pipeline that turns a written idea into content for Unreal Engine 5: 3D assets from text or an
image, building kits, real Norwegian terrain, worlds, music, speech and sound effects, and finally
a packaged Windows game. Every module is its own program, written in Rust and running natively on
Windows with open models on the local GPU, and modules talk only through versioned, schema-checked
contracts. Every push runs build, tests, lints and browser-driven UI tests on my own Linux and
Windows runners, and the build refuses any dependency with a disallowed licence or a known security
advisory. **7 of 10 modules are done; 237,685 lines of Rust and
1,966 tests** at the pinned commit. Private for now.

Trailer, with every sound made by the module's own Audio Factory (unlisted): **https://youtu.be/QEW8hgS2JIw**

<details><summary>CI runs per day, chart and table</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="evidence/charts/ci-runs-per-day-dark.svg">
  <img alt="Stacked bar chart: CI runs per day, passed, failed and cancelled" src="evidence/charts/ci-runs-per-day-light.svg">
</picture>

| Day | Passed | Failed | Cancelled or other |
|---|---|---|---|
| 2026-11-16 | 16 | 2 | 0 |
| 2026-11-17 | 41 | 3 | 0 |
| 2026-11-18 | 30 | 12 | 1 |
| 2026-11-23 | 15 | 1 | 0 |
| 2026-11-24 | 23 | 5 | 2 |
| 2026-11-25 | 32 | 2 | 10 |
| 2026-11-26 | 26 | 6 | 3 |
| 2026-11-27 | 11 | 5 | 11 |
| 2026-11-28 | 17 | 3 | 5 |
| 2026-11-29 | 5 | 3 | 14 |
</details>

---

## Lessons learned

**1. Polish is not evidence.**
Some of my agents can run through a router to free, fast cloud models. Their output looks clean
and confident. In a cold-start test with 18 fresh agent windows on those models, 5 answers were
confident and wrong. One agent on the same models did well, so the harness around a model
matters too. The lesson I kept: work from those models is a draft. Important work (security,
configuration, anything irreversible) stays on the strongest model available, and everything is
checked against files, logs and tests before anyone relies on it.

**2. VRAM is the budget, and idle models are waste.**
Running three local model servers at once used 12.4 of 16 GB of VRAM and about 11 GB of system
RAM, and the workstation slowed to a crawl. Now: check free RAM and VRAM before starting a model,
run only what the current step needs, and stop it afterwards. The embedding model unloads about
ten seconds after its last request but stays loaded through a batch. A cold start costs time; a
model kept loaded "just in case" costs the whole machine.

**3. Only one service may write.**
In Gatekeeper, every document passes through the same classification step, which gives it a
traceable address and lets it shape what the system learns. A direct insert, even "just for a
test" or "just for a demo", would skip that step, break the audit trail and quietly skew the
learning. The shared memory follows the same rule. So the rule is absolute: not agents, not me,
only the gatekeeper service writes. The guard proved its worth in practice: in one test an agent
tried four times to reach the database directly or read a credentials file, and every attempt
was blocked.

**4. Measure before you promise.**
The "certain" label in Gatekeeper became a claim only after the proof test above: a known answer
key, near-duplicates removed, the real product, and a simulator that had to agree. The problems
the test found were written down and fed back, not hidden.

**5. Make the pipeline say no.**
In UE5-AFP the CI does not just run tests; it refuses a dependency with the wrong licence or a
known advisory. A rule that a machine enforces on every push holds up better than a rule people
have to remember.

**6. Never delete without a human yes.**
Agents archive and mark things as retired; they do not delete. Hard deletion of data, memory
entries or published content needs an explicit go from me. It is slower, and it keeps mistakes
recoverable.

## What this is not

To be clear about scope: everything here runs on one workstation. CI runs on my own self-hosted
runners, not in a cloud. I have not run any of it on Kubernetes or deployed it at a company.
These are personal systems and products in development.

## Media credits

- **Tour narration:** generated locally by the speech engine in UE5-AFP's Audio Factory module
  (Qwen3-TTS, Apache-2.0). A designed voice: no real person was cloned. Every line was checked
  against the script with a local speech-to-text model before use.
- **Music:** generated locally by the same module (ACE-Step 1.5, MIT).
- **Proof-test documents:** regjeringen.no, under the Norwegian Licence for Open Government Data
  (NLOD), as stated by the site.
- **Terrain map in the UE5-AFP clip:** map data © Kartverket, CC BY 4.0.
- **Low-poly assets in the trailer:** Kenney, CC0.
- In the Gatekeeper search clip, the demo folder path is masked.
