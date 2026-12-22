---
theme: seriph
title: SysMon
info: |
  ## SysMon
  Private infrastructure with a cloud-console feel.
  Homelab & SMB - containers, compute, storage, local LLMs.
class: text-center
transition: slide-left
mdc: true
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
fonts:
  sans: Nunito Sans
  serif: Roboto Slab
  mono: Fira Code
---

# SysMon

<div class="pt-8 text-xl opacity-90">
  A control plane for private infrastructure.<br/>
  Containers, resource groups, and local LLMs - on <b>your</b> hardware.
</div>

<div class="pt-10 opacity-70 text-sm">
  Containers · Compute Groups · Storage Groups · Local LLMs
</div>

---
layout: center
transition: fade-out
---

# The problem

Shared hosts need governance. Without it, one bad deploy - or one oversized model - can take down everything else.

<div class="pt-8 opacity-80">
  Homelabs and small teams already own the hardware.<br/>
  What’s missing is a product that feels like a cloud console, without the cloud.
</div>

---
transition: slide-left
---

# Today’s reality

<div class="grid grid-cols-2 gap-8 pt-4">
<div>

### How people work around it

<v-clicks>

- SSH into the host and hope
- Hand-edit Compose flags for CPU / RAM
- Bind-mount anywhere on disk
- Install Ollama by hand, guess VRAM
- One user can exhaust the shared host

</v-clicks>

</div>
<div>

### What’s missing

<v-clicks>

- No named resource profiles
- No shared storage policy
- No tiered access control
- Tooling is either cloud consoles or the terminal
- Local LLM tooling rarely enforces host limits

</v-clicks>

</div>
</div>

---
layout: center
transition: fade-out
---

# Introducing SysMon

**A governed control plane for private infrastructure.**

<div class="pt-6 opacity-85">
  Deploy containers. Assign compute & storage like a catalog.<br/>
  Spawn local LLMs - only if they fit the rules.
</div>

<div class="pt-10 text-sm opacity-60">
  Target: homelab enthusiasts & small teams who want enterprise UX on their own metal.
</div>

---
transition: slide-left
---

# How we compare

| Existing tools               | SysMon                                            |
| ---------------------------- | ------------------------------------------------- |
| Cloud consoles (Azure / AWS) | Similar UX, on your own hardware                  |
| Portainer / Yacht            | Containers plus named compute & storage profiles  |
| Ollama / Open WebUI          | Local models gated by Compute Groups              |
| Raw Compose + scripts        | Visual path for juniors, Compose path for experts |
| Kubernetes ResourceQuotas    | Similar idea without requiring Kubernetes         |

<div class="pt-6 opacity-75 text-sm">
  We build on Docker, Podman, and Ollama - under one auth and policy model.
</div>

---
layout: center
transition: slide-left
---

# Four modules. One product.

<div class="grid grid-cols-2 gap-6 text-left pt-6 text-lg">

<div v-click class="p-4 border border-gray-500/30 rounded-lg">
  <div class="module-tag mb-2">Piotr</div>
  <b>Containers</b><br/>
  <span class="opacity-70 text-sm">Docker + Podman wrapper, visual & Compose deploy</span>
</div>

<div v-click class="p-4 border border-gray-500/30 rounded-lg">
  <div class="module-tag mb-2">Kuba</div>
  <b>Compute Groups</b><br/>
  <span class="opacity-70 text-sm">Named CPU · RAM · GPU profiles that inject limits</span>
</div>

<div v-click class="p-4 border border-gray-500/30 rounded-lg">
  <div class="module-tag mb-2">Igor</div>
  <b>Storage Groups</b><br/>
  <span class="opacity-70 text-sm">Approved paths + quotas for persistent data</span>
</div>

<div v-click class="p-4 border border-gray-500/30 rounded-lg">
  <div class="module-tag mb-2">Hriday</div>
  <b>Local LLMs</b><br/>
  <span class="opacity-70 text-sm">Ollama spawn, HF models, CG-validated</span>
</div>

</div>

---
layout: section
transition: slide-left
---

# 01 - Containers

<div class="opacity-70">Piotr</div>

---
transition: slide-left
---

# Containers - motivation

SysMon is, at its core, a **wrapper** for **Docker** and **Podman**.

<v-clicks>

- Reliability inherited from battle-tested engines
- REST APIs we call _for_ the user - no SSH ritual
- GUI for newcomers; documented engine behavior for experts
- **Any** compatible image - databases, PyTorch, your app
- Compose generation that already knows about Compute & Storage Groups

</v-clicks>

---
transition: slide-left
---

# Containers - who can use it

<div class="grid grid-cols-2 gap-8">
<div>

### Tier 3 / newer admin

Visual Builder → pick image → pick groups → Deploy

### Tier 1 power user

Paste existing `docker-compose.yml` → migrate a whole stack

</div>
<div>

### Everyday ops

Stop / delete from the UI - Backend talks to the engine

### After deploy

Telemetry stream: CPU, memory, disk

</div>
</div>

---
class: slide-title-sm
transition: fade-out
---

# Containers - deploy path

<div class="flow-pipe">
  <div class="flow-step"><b>Frontend</b>POST /v1/containers</div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><b>Backend</b>validate via Auth</div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><b>Backend</b>inject CG + SG<br/>generate Compose</div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><b>Engine</b>create + start</div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><b>Frontend</b>201 + telemetry SSE</div>
</div>

<div class="text-sm opacity-70 pt-6 text-center">
  Stop / delete use the same chain: Frontend → Backend → Auth → Engine
</div>

---
layout: two-cols
transition: slide-left
---

# Containers - interface

<span class="pitch-kicker">Visual Builder</span>

Compose or form-based deploy - same path either way.

::right::

<div class="shot-frame mt-8">
  <img src="/screenshots/containers.png" alt="Containers Visual Builder UI" />
</div>

---
layout: center
class: shot-full-slide
transition: fade
---

<img class="shot-full-img" src="/screenshots/containers.png" alt="Containers Visual Builder UI full screen" />

---
layout: section
transition: slide-left
---

# 02 - Compute Groups

<div class="opacity-70">Kuba</div>

---
transition: slide-left
---

# Compute Groups - motivation

**Problem:** On a shared host, a container can eat _everything_ unless someone remembers the flags.

**Solution:** A **Compute Group** is a named profile - CPU cores, RAM, GPUs - defined by Tier 1/2. Users _select_ it; they don’t invent limits.

| Stakeholder | Win                                                   |
| ----------- | ----------------------------------------------------- |
| Tier 3      | Pick “Basic” - no cgroup literacy required            |
| Tier 1/2    | Define once, assign via permissions, change centrally |
| Org         | One runaway workload can’t starve the rest            |

---
transition: slide-left
---

# Compute Groups - vs the field

| Tool            | Approach                     | SysMon angle                           |
| --------------- | ---------------------------- | -------------------------------------- |
| Docker / Podman | Optional per-container flags | Reusable admin profiles, auto-injected |
| Kubernetes      | ResourceQuota / namespaces   | Same idea, **without** requiring K8s   |
| Portainer       | Limits in advanced settings  | Named profiles assigned to people      |
| Azure / AWS     | Pick a size from a catalog   | Catalog UX on **private** hardware     |

<div class="pt-4 opacity-80 text-sm" v-click>
  Limits already exist in the engine. SysMon adds reusable profiles, permissions, and host validation in one workflow.
</div>

---
transition: slide-left
---

# Compute Groups - usage story

Example: university server, student PostgreSQL, group **Basic** = 2 cores / 4 GB / no GPU.

<v-clicks>

1. **Admin** creates Basic, authorizes the student team
2. **Student** deploys via Visual Builder, selects Basic → Compose gets `deploy.resources`
3. **Oversized LLM** against Basic → refused with conflict - host stays healthy
4. Later admin raises limits centrally if the team grows

</v-clicks>

<div class="pt-6 opacity-75" v-click>
  The same group type applies to containers and LLM spawns.
</div>

---
class: slide-title-sm
transition: fade-out
---

# Compute Groups - one group, two consumers

<div class="diagram-fit">

```mermaid
flowchart LR
    G["Compute Group<br/>2 CPU · 4 GB · 0 GPU"]
    G --> D[Container deploy]
    G --> L[LLM spawn]
    D --> E[Inject Compose limits]
    E --> R[Engine enforces]
    L --> V{Fits group?}
    V -->|yes| O[Ollama starts]
    V -->|no| X[409 refused]
```

</div>

---
layout: two-cols
transition: slide-left
---

# Compute Groups - interface

<span class="pitch-kicker">Manage groups</span>

Name a profile once - CPU, RAM, GPU - then users only select it.

::right::

<div class="shot-frame mt-8">
  <img src="/screenshots/compute-groups.png" alt="Compute Groups manage form UI" />
</div>

---
layout: center
class: shot-full-slide
transition: fade
---

<img class="shot-full-img" src="/screenshots/compute-groups.png" alt="Compute Groups UI full screen" />

---
layout: section
transition: slide-left
---

# 03 - Storage Groups

<div class="opacity-70">Igor</div>

---
transition: slide-left
---

# Storage Groups - motivation

**Problem:** Persistent data needs host paths. Free-for-all bind mounts + no quotas = one database fills the disk.

**Solution:** A **Storage Group** = approved host directory + quota. Users select the group; SysMon maps volumes inside it and validates before Compose generation.

| Stakeholder   | Win                                          |
| ------------- | -------------------------------------------- |
| App user      | Persist data without knowing the filesystem  |
| Administrator | Boundaries, permissions, limits in one place |
| Organization  | Fewer “disk full” surprises on shared hosts  |

---
transition: slide-left
---

# Storage Groups - usage story

Demo group: **Student Projects** → `/srv/sysmon/student-projects` · **50 GB**.

<v-clicks>

1. **Admin** creates the group, sets quota, authorizes the team
2. **Student** deploys PostgreSQL, selects the group → data under the approved path
3. **Quota nearly full** (48/50 GB) + new alloc needs 5 GB → deployment stopped before damage
4. Admin raises quota or cleans up - user retries

</v-clicks>

<div class="pt-6 text-sm opacity-75" v-click>
  Same pattern as Compute Groups: select an approved profile instead of inventing a host path.
</div>

---
class: slide-title-sm
transition: fade-out
---

# Storage Groups - deploy validation

<div class="flow-pipe">
  <div class="flow-step"><b>Frontend</b>deploy + Storage Group</div>
  <div class="flow-arrow">→</div>
  <div class="flow-step"><b>Backend</b>check permission<br/>+ quota</div>
</div>

<div class="flow-alt">
  <div class="bad">
    <b style="color:#f87171">Rejected</b><br/>
    error back to UI - nothing deployed
  </div>
  <div class="good">
    <b style="color:#34d399">Approved</b><br/>
    Compose + mount → Engine → result<br/>
    <span class="opacity-70 text-sm">ok / fail / draft if engine down</span>
  </div>
</div>

---
layout: two-cols
transition: slide-left
---

# Storage Groups - interface

<span class="pitch-kicker">Manage groups</span>

Approved paths and quotas - persistent data without “bind-mount anywhere.”

::right::

<div class="shot-frame mt-8">
  <img src="/screenshots/storage-groups.png" alt="Storage Groups manage form UI" />
</div>

---
layout: center
class: shot-full-slide
transition: fade
---

<img class="shot-full-img" src="/screenshots/storage-groups.png" alt="Storage Groups UI full screen" />

---
layout: section
transition: slide-left
---

# 04 - Local LLMs

<div class="opacity-70">Hriday</div>

---
layout: center
transition: fade-out
---

# Local LLMs, with resource checks

<div class="pt-6 opacity-80">
  SysMon’s LLM console: paste a HuggingFace model, configure runtime options,<br/>
  spawn <b>Ollama</b> only if it fits the assigned Compute Group.
</div>

---
transition: slide-left
---

# LLMs - motivation

Without SysMon, “run a local model” means:

<v-clicks>

1. Install a runtime by hand
2. Guess VRAM / RAM
3. Fight ports and leftover processes
4. Hope nobody starts a 70B on the shared GPU box

</v-clicks>

---
transition: slide-left
---

# LLMs - vs the field

| Tool                     | Strength           | Gap SysMon fills                                |
| ------------------------ | ------------------ | ----------------------------------------------- |
| Ollama CLI               | Great runtime      | No tiers, no CG gates, no shared admin console  |
| Open WebUI               | Chat UX            | Chat ≠ orchestration / host governance          |
| Portainer                | Container UX       | HF paste-and-go + CG validation not first-class |
| Azure / AWS LLM consoles | Polished deploy UX | Cloud cost, lock-in, data residency             |

<div class="pt-4 opacity-80 text-sm" v-click>
  Ollama stays the runtime. SysMon adds install, policy checks, and instance management.
</div>

---
transition: slide-left
---

# LLMs - anyone can use it

| Persona                  | What they do                                                           |
| ------------------------ | ---------------------------------------------------------------------- |
| **Hriday** (SMB, Tier 3) | Paste a small HF model → Spawn → private office assistant, no API keys |
| **Kuba** (homelab)       | Light vs GPU Full groups - shared box stays healthy                    |
| **Igor** (student)       | Blocked on a huge model → learns by retrying smaller                   |
| **Piotr** (Tier 1)       | GPU split, fixed ports, A/B multiple instances                         |

<div class="pt-4 opacity-75 text-sm" v-click>
  Same console for every tier; Compute Groups decide how much they can use.
</div>

---
class: slide-title-sm
transition: fade-out
---

# LLMs - spawn flow

<div class="diagram-fit compact">

```mermaid
flowchart LR
    A[Console] --> B[Configure]
    B --> C[Spawn]
    C --> D[Ensure Ollama]
    D --> E{Fits CG?}
    E -->|no| X[Stop]
    E -->|yes| F{Port free?}
    F -->|no| X
    F -->|yes| G[Pull · Start · Register]
    G --> H[Endpoint]
```

</div>

<div class="text-sm opacity-70 pt-1 text-center">
  Fail closed: install · CG · port · start - never a fake success
</div>

---
class: slide-title-sm
transition: slide-left
---

# LLMs - where it sits

<div class="diagram-fit">

```mermaid
flowchart LR
    FE[Frontend] -->|/v1/llms| BE[Backend]
    BE <--> Auth[Auth]
    BE --> O[Ollama]
    BE --> CG[Compute Group]
```

</div>

<div class="text-sm opacity-70 pt-1 text-center">
  Frontend never talks to Ollama directly - Backend owns install, policy, lifecycle
</div>

---
layout: two-cols
transition: slide-left
---

# LLMs - interface

<span class="pitch-kicker">Instance list</span>

Spawn local models behind the same auth and Compute Group checks.

::right::

<div class="shot-frame mt-8">
  <img src="/screenshots/llms.png" alt="LLM Console instance list UI" />
</div>

---
layout: center
class: shot-full-slide
transition: fade
---

<img class="shot-full-img" src="/screenshots/llms.png" alt="LLM Console UI full screen" />

---
layout: section
transition: slide-left
---

# Putting it together


---
transition: fade-out
---

# End-to-end example

University / SMB shared server.

<v-clicks>

1. Tier 1 creates **Basic Compute** (2 CPU / 4 GB) and **Student Projects** storage (50 GB)
2. Student deploys **PostgreSQL** via Visual Builder - picks both groups
3. Compose is generated with limits + approved mounts - engine runs it
4. Same student tries a **large LLM** on Basic → **blocked**
5. Smaller model fits → Ollama endpoint appears in the console

</v-clicks>

<div class="pt-6" v-click>
  Containers, groups, and LLMs share the same auth and resource model.
</div>

---
class: slide-title-sm
transition: slide-left
---

# Architecture at a glance

<div class="diagram-fit compact">

```mermaid
flowchart LR
    FE[Frontend] --> BE[Backend]
    BE --> AUTH[Auth]
    BE --> ENG[Docker / Podman]
    BE --> OLL[Ollama]
```

</div>

<div class="grid grid-cols-3 gap-4 pt-4 text-sm">
  <div v-click><b>REST /v1</b><br/><span class="opacity-70">Bearer token on every call</span></div>
  <div v-click><b>Fail closed</b><br/><span class="opacity-70">Quota / CG / port / auth</span></div>
  <div v-click><b>Draft on engine down</b><br/><span class="opacity-70">Don’t pretend success</span></div>
</div>

---
layout: center
transition: fade-out
---

# Closing

**SysMon** is a governed control plane for private infrastructure:

<div class="pt-6 text-left inline-block">

- **Containers** - Docker and Podman through a web UI
- **Compute Groups** - named CPU / RAM / GPU profiles
- **Storage Groups** - approved paths and quotas
- **LLMs** - local inference under the same resource rules

</div>

---
layout: center
class: text-center
transition: slide-left
---

# Thank you

<div class="pt-4 opacity-80">Questions?</div>

<div class="pt-10 opacity-70 text-sm">
  Piotr · Containers &nbsp;·&nbsp;
  Kuba · Compute Groups &nbsp;·&nbsp;
  Igor · Storage Groups &nbsp;·&nbsp;
  Hriday · LLMs
</div>
