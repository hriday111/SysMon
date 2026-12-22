---
stylesheet:
  - report.css
---

# SysMon

**Final system specification, Checkpoint 5**

<div class="cover-meta">

**Document type:** Final system specification (PDF compiled from this Markdown file)  
**Audience:** Implementation teams and the assigned review team  
**Related Checkpoint 4 artefacts:** presentation and sample interface, shared separately and not reviewed as part of this specification  
**Date:** 22 December 2026

</div>

| Member | Module | Responsibility in this specification |
| --- | --- | --- |
| Piotr | Containers | Docker and Podman wrapper, Visual Builder, Compose deploy, stop and delete, telemetry |
| Kuba | Compute Groups | Named CPU, RAM and GPU profiles; host validation; limit injection |
| Igor | Storage Groups | Approved host paths, quotas, volume mapping during deploy |
| Hriday | Local LLMs | Ollama runtime, HuggingFace spawn, Compute Group fit check, instance lifecycle |

This document is written so that several groups can implement against one contract. Functionality, structure, business objects and communication are described together. Diagrams are the Checkpoint 1 to 3 figures, printed for A4. Message fields used by more than one group are specified in Section 5 and Appendix B. The machine-readable OpenAPI files live in [`openapi/`](./openapi/).

This Markdown file is the source compiled by the repository workflow into `Report5.pdf`.

## Contents

1. Goal and general concept
2. System functionality
3. System structure
4. Key business objects
5. Communication scenarios
6. Appendix A. Remaining diagrams
7. Appendix B. OpenAPI specifications

# 1. Goal and general concept

SysMon is a control plane for private infrastructure. The intended operators are homelab enthusiasts and small teams that already own a machine, or a small cluster of machines, and want a product that feels like an enterprise cloud console without sending data, billing or identity to a public cloud. The product wraps well-known runtimes rather than inventing a new container engine or a new model server. Docker and Podman remain the container engines. Ollama remains the local model runtime. SysMon adds identity, permission, resource policy, and a guided user interface on top of those engines.

The design problem is shared-host governance. On an unmanaged host, one container can consume every CPU cycle and every gigabyte of RAM. One bind mount can fill the root filesystem. One oversized model can occupy the GPU and starve every neighbouring service. Existing workarounds push that risk onto people: SSH into the host, hand-edit Compose flags, bind-mount anywhere on disk, install Ollama by hand, and hope nobody starts a model that does not fit. Cloud consoles solve the experience problem by taking the hardware away. Portainer and similar panels improve container operations, but they do not treat named compute profiles, named storage quotas and local model spawn as one policy language.

SysMon's concept is therefore: **select approved profiles, never invent host limits or host paths at deploy time**. A Tier 1 or Tier 2 administrator creates Compute Groups and Storage Groups. Lower-tier administrators deploy containers and spawn models by choosing those groups. The backend injects the limits and approved paths, validates that the request fits, and only then talks to Docker, Podman or Ollama. Failure is closed. A missing token, a missing permission, a quota overflow, a model that does not fit, a busy port, or an unreachable engine never produces a fake success.

The target experience is dual. A newer administrator uses the Visual Builder: pick an image, pick groups, deploy. A senior administrator can paste an existing Compose file and migrate a stack. Both paths end in the same backend checks. The same Compute Group that caps a PostgreSQL container also decides whether a HuggingFace model may start. That shared vocabulary is the product's main idea: containers ship applications, LLMs ship local inference, and both obey the same resource law.

## 1.1 Comparison with neighbouring tools

| Existing approach | What it already does well | Where SysMon is aimed |
| --- | --- | --- |
| Azure or AWS consoles | Catalog UX, guided deploy, identity | Similar UX on the operator's own hardware |
| Portainer or Yacht | Container lifecycle in a browser | Containers plus named compute and storage profiles assigned to people |
| Ollama CLI or Open WebUI | Local runtime and chat | Spawn, list, stop and restart under Compute Group checks and shared auth |
| Raw Compose and scripts | Full expert control | Visual path for newer admins, Compose path for experts, both validated |
| Kubernetes ResourceQuota | Namespace-level caps | Similar governance without requiring Kubernetes |

SysMon does not claim to invent CPU limits, disk quotas or local inference. Those mechanisms already exist in the engines. The contribution is the combination: administrator-defined profiles, tiered permissions, host-capacity checks, and one deployment workflow that applies the same policy to containers and models.

## 1.2 Scope of the final specification

Checkpoint 1 defined the goal, modules, user stories and use cases. Checkpoint 2 added acceptance criteria, activity diagrams and state diagrams. Checkpoint 3 defined sequence diagrams and message shapes, with OpenAPI drafts for users, compute groups and storage groups. Checkpoint 4 produced the combined presentation and a sample interface. This Checkpoint 5 document is the final specification. It consolidates those artefacts, completes the API contracts for authentication, containers and LLMs, and describes the sample interface as the intended operator surface.

Network profile management and a firewall rules manager appeared as a "should have" in the first overview. They are not part of the must-have implementation surface for this specification. Telemetry of CPU, memory and disk is specified because deploy success is otherwise hard to observe, and because the sample interface and presentation treat post-deploy metrics as part of everyday operations.

The Checkpoint 1 diagram stored as `use_case_diagram.svg` is in fact a class diagram of the domain and services. It is used in Section 3 as the structural model. Use-case diagrams are the module diagrams from the same checkpoint.

# 2. System functionality

## 2.1 Actors and tiers

Every operator of SysMon is an authenticated administrator. The word "admin" here means a person allowed to use the console, not necessarily a person with unrestricted host power. Tiers split that power. Tier 1 is the highest tier.

| Tier | Typical person | What they may do |
| --- | --- | --- |
| Tier 1 | Owner of the host, senior operator | Create and delete users, change tiers and permissions, manage groups, deploy unrestricted or high-limit workloads, paste Compose files, spawn models within assigned groups |
| Tier 2 | Trusted operator | Create, modify and delete Compute Groups and Storage Groups when permitted; deploy and spawn within assigned groups |
| Tier 3 | Newer administrator, student, junior colleague | Use assigned groups, deploy through the Visual Builder, spawn models that fit the assigned Compute Group, operate owned containers and instances |

A newly created user starts with no permissions. Access to a container, a Compute Group, a Storage Group or an LLM instance is granted explicitly: see, use, modify, delete, and create, scoped to a resource. This is why a Tier 3 user can run a database without being able to raise the CPU cap that protects the rest of the host.

## 2.2 Feature set and priorities

The must-have core is a working container wrapper plus enforceable Compute Groups and Storage Groups. Without those three, a team cannot safely share a host. Support for both Docker and Podman, Compose-based creation, and LLM orchestration are should-have features that the current design already specifies in detail, because they are part of the product the team presented. Telemetry is specified as an operational companion to deploy.

- **Containers.** Create from Visual Builder or Compose, choose Docker or Podman, start, stop, delete, list, and stream telemetry.
- **Compute Groups.** Create named profiles with CPU cores, RAM and GPU count. Validate against host hardware. Assign to users. Inject limits at deploy time. Refuse LLM spawns that do not fit.
- **Storage Groups.** Create named groups with a host path and a quota. Map persistent volumes only inside that path. Refuse deploy when the quota cannot accept the request. Refuse delete or unsafe shrink while the group is in use.
- **Local LLMs.** Ensure Ollama is installed, accept a HuggingFace repository, context length, GPU layer split and port, validate against the assigned Compute Group, pull, start, list, stop and restart.
- **Identity.** Login, bearer tokens, user CRUD, tier changes, permission changes, password-confirmed deletion.

## 2.3 Module discussions

### 2.3.1 Containers

SysMon is, at its core, a wrapper around Docker and Podman. Reliability is inherited from those engines. Both expose documented APIs, so the backend can perform create, start, stop and delete on behalf of the user. A newer administrator never needs to learn those endpoints. An expert can still reason about failures because the engine behaviour is the engine's own behaviour.

The Visual Builder collects a name, an image reference, an engine, a Compute Group and a Storage Group. The backend generates a Compose document that already contains the group's resource limits and the approved volume paths. The advanced path accepts a pasted Compose file. In both cases the same checks run before the engine is asked to create anything. After a successful start, the frontend opens a telemetry stream. Stop and delete reuse the same chain: frontend, backend, authentication, engine.

Image choice is intentionally open. Databases, PyTorch images and custom applications are all valid if the chosen engine can run them. SysMon does not restrict the catalog. It restricts the resources and the disk paths that the resulting container may consume.

<figure class="shot">
  <img src="assets/screenshots/containers.png" alt="Containers Visual Builder"/>
  <figcaption>Figure 1. Sample interface: Containers Visual Builder. The operator chooses name, image, engine, Compute Group and Storage Group, then confirms. Dropdowns list only groups the operator may use, plus an option to add a new group when the caller is allowed to create one.</figcaption>
</figure>

The screenshot shows the intended everyday path. The left navigation is the product map: Containers, Compute groups, Storage groups, LLM console, then environment items (Images, Docker, Podman) and Users. The form is a table of fields rather than a raw Compose editor. That is deliberate. A Tier 3 operator should be able to deploy `mysql:8.4` as `database_1` on Docker, attached to `compute_group_1_tiny` and `general_storage`, without writing YAML. The same values later appear in the generated Compose file, with limits and mounts filled in by the backend.

### 2.3.2 Compute Groups

On a shared host a container may use as much CPU and memory as the kernel allows unless a limit is set. If every user writes those flags by hand, administrators must keep reviewing deployment files, and one runaway workload can slow or stop every neighbour. A Compute Group is the named answer: CPU cores, RAM and GPU count, defined once by Tier 1 or Tier 2, selected later by anyone authorised to use it.

The group is useful to three stakeholders. A Tier 3 operator picks "Basic" and does not need cgroup literacy. A Tier 1 or Tier 2 operator defines the profile, assigns it through permissions, and later raises it in one place. The organisation reduces outages and treats GPUs as a deliberate allocation. Limits already exist in Docker and Podman. SysMon's addition is that the limits become a reusable object with permissions and host validation.

The running example used throughout the earlier checkpoints is a university or small-business server. An administrator creates Basic Compute with 2 CPU cores and 4 GB of RAM and authorises a student team. The student deploys PostgreSQL and selects Basic. The generated Compose file carries those limits. If the same student later tries to spawn a model that needs more memory than Basic allows, the spawn is refused and the host stays healthy. If the team grows, the administrator raises the group centrally.

<figure class="shot">
  <img src="assets/screenshots/compute-groups.png" alt="Compute Group detail"/>
  <figcaption>Figure 2. Sample interface: Compute Group detail for <code>compute_group_1_tiny</code>. The left column shows identity and limits (1 CPU, 2 GB RAM, no VRAM). The right column shows assigned users and remaining usage. Delete and Edit are administrator actions.</figcaption>
</figure>

The detail view makes the business object inspectable. The operator sees the identifier, the limits, the creation date and the status. Assigned users are listed separately from usage, because permission to use a group and current consumption of that group are different facts. Edit reopens the limit form. Delete is refused while users or running deployments still depend on the group.

<div class="pair">
<figure class="diagram">
  <img src="diagrams/compute_groups.svg" alt="Compute Group use cases"/>
  <figcaption>Figure 3. Compute Group use cases. Tier 1 and Tier 2 create, modify and delete. Authorised users use a group during deploy.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/storage_groups.svg" alt="Storage Group use cases"/>
  <figcaption>Figure 4. Storage Group use cases. The same actor split applies: managers define the group, authorised users consume it.</figcaption>
</figure>
</div>

Create and modify include host validation. Use includes a permission check. Those two includes are why a group is not merely a label in the user interface.

### 2.3.3 Storage Groups

Persistent container data needs a host path. If every user bind-mounts an arbitrary directory, two failures follow: a workload can write outside the intended area, and one database can fill the disk. A Storage Group is an approved host directory plus a quota. Users select the group. SysMon maps volumes inside it and checks capacity before Compose generation.

The running example is Student Projects, path `/srv/sysmon/student-projects`, quota 50 GB. An administrator creates the group and authorises the team. A student deploys PostgreSQL and selects the group, so database files land under the approved path. If the group already holds 48 GB and a new allocation needs 5 GB, deployment stops before damage. The administrator then raises the quota or arranges cleanup, and the user retries. Existing files are not deleted automatically.

<figure class="shot">
  <img src="assets/screenshots/storage-groups.png" alt="Storage Group detail"/>
  <figcaption>Figure 5. Sample interface: Storage Group detail for <code>general_storage</code>. The left column shows path, total memory, free memory, creation date and status. The right column shows assigned users and a usage breakdown (reserved, in use, free).</figcaption>
</figure>

The sample uses "memory" as the on-screen label for storage capacity, matching the current mock-up. In the API the same quantities are `quotaBytes` and `usedBytes`. The usage bar is the operator-facing form of the quota check that the backend performs at deploy time. Status "In use" is the visible reason a delete would currently be refused.

### 2.3.4 Local LLMs

Running a local model without orchestration usually means installing a runtime by hand, guessing VRAM and RAM, fighting ports and leftover processes, and hoping nobody starts a 70B model on a shared GPU box. SysMon's LLM console keeps Ollama as the runtime and adds install, policy and lifecycle. Any authenticated tier may open the console. The assigned Compute Group still decides what may start.

The spawn path is: open the console, ensure Ollama, paste a HuggingFace repository, set context length, GPU layers and port, validate against the Compute Group, then start. On success the console shows an endpoint. Later the same console lists instances and can stop or restart them. Abnormal paths fail closed: install failure, model too large, port busy, pull failure, start failure. A cancelled stop leaves the running instance unchanged.

Four usage stories from the presentation, recast with the team as personas, show the same console serving different people. Hriday, a Tier 3 operator in a small office, pastes a small model and gets a private assistant with no vendor API key. Kuba, on a shared homelab box, separates Light and GPU Full groups so one roommate cannot take the whole machine. Igor, a student, is blocked on a huge model, retries with a smaller one, and learns the resource rule from the error. Piotr, a Tier 1 operator, sets GPU layers, pins a port for a reverse proxy, and runs more than one instance while comparing models.

<figure class="shot">
  <img src="assets/screenshots/llms.png" alt="LLM console instance list"/>
  <figcaption>Figure 6. Sample interface: LLM console instance list. Columns are instance id, name, HuggingFace model, port, Compute Group and status. Actions are Stop selected and Spawn model.</figcaption>
</figure>

The list is the operational view after spawn. `llama3-office` is running on port 11434 under `compute_group_1_tiny`. `qwen-lab` is stopped on port 11435 under `builder`. The Compute Group column is the visible reminder that a model is never "just a process": it is a governed consumer of a named profile. Spawn model opens the form with HuggingFace repository, context length, GPU layers, port and Compute Group.

<div class="pair">
<figure class="diagram">
  <img src="diagrams/spawn_llm.svg" alt="Spawn LLM"/>
  <figcaption>Figure 7. Spawn LLM server, including Ensure Ollama and the Compute Group fit check.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/ensure_ollama.svg" alt="Ensure Ollama"/>
  <figcaption>Figure 8. Ensure Ollama runtime. Install happens only when the runtime is missing.</figcaption>
</figure>
</div>

<figure class="diagram wide">
  <img src="diagrams/manage_llm_instances.svg" alt="Manage LLM instances"/>
  <figcaption>Figure 9. Manage running LLM instances: list, stop and restart.</figcaption>
</figure>

## 2.4 User stories and acceptance criteria

Each key story is given with its reverse side: acceptance criteria and the edge cases that implementation and review should treat as required behaviour. These criteria are the contract between the user-facing story and the later API.

### US1. Resource governance

**Front.** As a Tier 1 admin, I want to create a Basic Compute Group that restricts deployments to 2 CPU cores and 4 GB of RAM, so that lower-tier users cannot accidentally exhaust the host.

**Acceptance criteria.**

1. The admin opens Manage Groups, chooses Create New Compute Group, and specifies name, CPU, RAM and GPU restrictions.
2. For 2 CPU cores and 4 GB of RAM the group is created and listed as Basic Compute Group.
3. A container deployed with this group has those CPU and RAM limits in the generated Compose file, enforced at the cgroup level by the engine.
4. Users of a lower tier cannot raise, edit or bypass the limits.

**Edge cases.** Values above host hardware are rejected and no group is created. A group still in use cannot be deleted. Cancel creates nothing. Whether running containers are restarted when a group's limits change remains an implementation decision; until that decision is made, a limit change applies to subsequent deployments and the previous configuration stays in force if validation fails.

### US2. Storage quotas

**Front.** As a Tier 1 admin, I want to create a Storage Group with a 50 GB quota, so that Visual Builder deployments can only map volumes into that restricted folder and cannot fill the host root drive.

**Acceptance criteria.**

1. The admin chooses Create New Storage Group and specifies name and quota.
2. The system creates or binds a host directory for the group and records the quota.
3. In the Visual Builder, persistent data can only be mapped to folders inside the chosen Storage Group.

**Edge cases.** A quota larger than free host space is rejected. A host path outside the group is refused. When the quota is exhausted, Compose generation stops and the operator is told the pool is full. A group still in use cannot be deleted. Lowering a quota below current usage is rejected and the old quota remains.

### US3. Visual deployment

**Front.** As a Tier 3 admin, I want to attach a Docker image and select a pre-approved Compute Group and Storage Group, so that the system generates a compliant Compose file.

**Acceptance criteria.**

1. The admin opens Create Container, selects Visual Builder, and enters the image tag.
2. Only Compute Groups and Storage Groups assigned to the admin can be selected.
3. The admin selects Docker or Podman and clicks Deploy.
4. The backend generates Compose with the Compute Group limits and only the approved Storage Group paths.
5. After success the container is running and telemetry streaming begins.

**Edge cases.** Quota overflow halts generation. An unreachable engine saves the generated Compose as a draft and does not report success. The operator cannot edit the generated limits above the group.

### US4. Advanced deployment

**Front.** As a Tier 1 admin, I want to paste an existing `docker-compose.yml` so that a complex homelab stack can be migrated.

**Acceptance criteria.**

1. The admin opens Create Container, chooses the Compose option, and pastes or uploads the file.
2. Stacks with multiple services, networks and volumes are supported.
3. If a Compute Group or Storage Group is attached, its limits and path rules apply.
4. After deploy, the stack's containers appear in the list and begin streaming telemetry.

**Edge cases.** Invalid YAML is rejected with the error location and nothing is deployed. Host paths outside the attached Storage Group are rejected. An unreachable engine saves the pasted file as a draft.

### US5. Spawn LLM server

**Front.** As an authenticated admin of any tier, I want to spawn an Ollama server from a HuggingFace model under my assigned Compute Group limits, so that I can run local inference without installing or tuning the runtime on the host.

**Acceptance criteria.**

1. The admin opens the LLM console. If Ollama is missing, SysMon installs it before continuing.
2. The admin pastes a HuggingFace repository, sets context length, GPU layer split and port, then clicks Spawn.
3. SysMon validates estimated model requirements against the assigned Compute Group.
4. On success, Ollama listens on the chosen port with the configured model, and the instance appears in the console.
5. The admin can later stop or restart a listed instance from the console.

**Edge cases.** Install failure aborts spawn. A model that exceeds the group is refused with a Compute Group error. A busy port is refused and another port is requested. A start failure marks the instance failed. A cancelled stop leaves the instance running.

### US6. User administration

**Front.** As a Tier 1 admin, I want to create users, delete users and change their access, so that a team can share the host without sharing a root password.

**Acceptance criteria.**

1. Only Tier 1 can list, create, modify or delete users.
2. A new user is created with a name, password and tier, and with no permissions until access is granted.
3. Deletion requires the acting administrator's password and a confirmation step.
4. The last Tier 1 account cannot be deleted or demoted. An administrator cannot delete their own account through this flow.
5. Permission changes take effect as soon as they are accepted.

<div class="pair">
<figure class="diagram">
  <img src="diagrams/creating_users.svg" alt="Creating users"/>
  <figcaption>Figure 10. Creating users. Only a Tier 1 administrator performs this use case.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/deleting_users.svg" alt="Deleting users"/>
  <figcaption>Figure 11. Deleting users, including password confirmation and cancel.</figcaption>
</figure>
</div>

<figure class="diagram wide">
  <img src="diagrams/management_users.svg" alt="Managing user access"/>
  <figcaption>Figure 12. Managing user access: select a user, select a resource, grant or revoke permissions.</figcaption>
</figure>

## 2.5 Use case scenarios

The following scenarios use the Cockburn-style fields from Checkpoint 1, tightened so that a reviewer can walk the happy path and the main alternatives.

### UC1. Visual configuration and deployment with resource limits

| Field | Description |
| --- | --- |
| Primary actor | Admin, typically Tier 2 or Tier 3 |
| Preconditions | The admin is authenticated. Compute Groups and Storage Groups already exist and are assigned. |
| Success guarantee | Compose contains the group limits, volume paths sit inside the Storage Group, and the container is running. |

**Main success scenario.**

1. Admin opens Create Container and selects Visual Builder.
2. Admin enters the image repository tag.
3. Admin selects an assigned Compute Group.
4. Admin maps persistent data to an assigned Storage Group folder.
5. Admin selects Docker or Podman and clicks Deploy.
6. Backend injects limits and approved host paths into a generated Compose document.
7. Backend asks the engine to create and start the container.
8. Telemetry streaming begins.

**Extensions.** 6a. Storage quota exceeded: generation stops and the admin is told the pool is full. 7a. Engine unreachable: Compose is saved as a draft and the admin is notified. No running container is reported.

<figure class="diagram fit">
  <img src="diagrams/activity_container_deployment.svg" alt="Container deployment activity"/>
  <figcaption>Figure 13. Activity: container deployment. The swimlanes separate the administrator, the backend policy checks, and the container engine. Quota failure and engine-down draft are the two abnormal exits.</figcaption>
</figure>

The activity diagram is the behavioural form of UC1 and US3. The administrator never talks to the engine. The backend is the only lane that reads the Storage Group quota, writes limits into Compose, and decides whether a draft must be saved. The engine lane only executes a deployment that policy has already accepted.

### UC2. Creating a user

Primary actor: Tier 1. The admin opens Users, opens Add User, specifies name, password and tier, and commits. The system creates the account with no permissions. If the username is taken or the data is invalid, no account is created.

### UC3. Deleting a user

Primary actor: Tier 1. The admin selects Delete User, enters their own password and confirms. The account is removed. Cancel leaves the account unchanged. Deleting one's own account, or deleting the last Tier 1 account, is refused.

### UC4. Managing user access

Primary actor: Tier 1. The admin opens Users, chooses Manage Access, selects a user, selects a container or a group, grants or revokes see, use, modify, delete or create, and commits. The change is effective immediately. The same screen can lead into UC3.

### UC5. Creating Compute and Storage Groups

Primary actor: Tier 1 or Tier 2. The admin opens Manage Groups, chooses Create New Compute Group, specifies RAM, CPU and GPU, and the system checks that the values do not exceed host hardware. For a Storage Group the admin specifies the quota, and the system checks free disk. Invalid values return the admin to the form. A duplicate name is refused.

### UC6. Deleting Compute and Storage Groups

Primary actor: Tier 1 or Tier 2. The admin selects a group, chooses Delete, and confirms. The system first checks that the group is unused. If users, deployments or bound volumes remain, deletion is refused and the group stays.

### UC7. Managing existing groups

Primary actor: Tier 1 or Tier 2. The admin selects a group, changes limits or quota, and the system re-validates against hardware or free disk. A Storage Group quota cannot be lowered below current usage. Cancel leaves the previous values.

<figure class="diagram wide">
  <img src="diagrams/management_compute.svg" alt="Managing existing groups"/>
  <figcaption>Figure 14. Managing existing Compute and Storage Groups: modify, validate, apply, or cancel.</figcaption>
</figure>

### UC8. Spawn LLM server

| Field | Description |
| --- | --- |
| Primary actor | Admin of Tier 1, 2 or 3 |
| Preconditions | The admin is authenticated and assigned a Compute Group. |
| Success | Ollama listens on the chosen port with the configured model, inside Compute Group limits. |
| Failure | No server is left listening as a successful instance. |

1. Admin opens the LLM console.
2. SysMon ensures Ollama is installed, installing it on first use if needed.
3. Admin pastes a HuggingFace repository.
4. Admin sets context length, GPU layers and port.
5. SysMon estimates model needs and compares them with the Compute Group.
6. Admin clicks Spawn.
7. SysMon pulls the model if needed and starts the server.

**Extensions.** 2a. Install fails: the flow stops with an error. 5a. Model exceeds the group: spawn is refused. Port already in use: spawn is refused and another port is requested.

### UC9. Manage LLM instances

The admin lists instances, selects one, and chooses Stop or Restart. Stop asks for confirmation. Cancel leaves the server running. Restart reuses the same model, port and runtime parameters. A stop or restart against a server that is not in the expected state is refused.

# 3. System structure

## 3.1 Components

SysMon is split into a small set of components so that several implementation groups can work in parallel. The frontend never talks to Docker, Podman or Ollama. The backend is the only orchestrator. Authentication is a separate authority for tokens, tiers and permissions. The engines remain external systems.

| Component | Role | Talks to |
| --- | --- | --- |
| SysMon Frontend | Console UI: navigation, forms, lists, confirmations, telemetry display | Backend only, over HTTPS REST and SSE |
| SysMon Backend | Orchestration, group policy, Compose generation, host filesystem, LLM lifecycle, telemetry aggregation | Frontend, Auth, container engine, Ollama, host filesystem |
| Authentication System | Login, token issue and validation, user records, tiers, permissions | Frontend for login; Backend for every authorised call |
| Container Engine | Docker or Podman daemon | Backend |
| Ollama Runtime | Install target, model pull, local inference server | Backend |
| Host filesystem | Storage Group directories and usage accounting | Backend |

<figure class="diagram fit">
  <img src="diagrams/class_domain.png" alt="Domain model classes"/>
  <figcaption>Figure 15. Domain classes from Checkpoint 1. ContainerConfig is constrained by a Compute Group and stores data in a Storage Group, then generates a ComposeDeployment that controls a Container.</figcaption>
</figure>

<figure class="diagram wide">
  <img src="diagrams/class_services.png" alt="Service classes"/>
  <figcaption>Figure 15b. Service classes. StorageService owns group creation and path lookup. OrchestrationService owns deploy, UI-config creation and container synchronisation.</figcaption>
</figure>

The class diagram is the structural companion to the component list. It shows why deploy is not a single "run this image" call. A ContainerConfig is incomplete until it is bound to a Compute Group and a Storage Group. ComposeDeployment is the artefact that carries those bindings to the engine. StorageService owns group creation and path lookup. OrchestrationService owns deploy, UI-config creation and container synchronisation. NodeMetrics is the telemetry record attached to a running container.

Later checkpoints added User permissions, LLM instances and explicit API identifiers. Those objects are specified in Section 4. The class diagram remains useful because it still shows the dependency that every later API must preserve: a container configuration is constrained by groups before a deployment exists.

## 3.2 Inner workings of each component

### Frontend

The frontend is a browser console. After login it stores the bearer token and sends it on every request. Navigation is resource-oriented: Containers, Compute Groups, Storage Groups, LLM console, Images, Docker, Podman, Users. List screens load arrays from the backend and never invent resource identifiers. Forms send the identifiers of groups the user selected. Destructive actions ask for confirmation. Telemetry is consumed as an event stream and rendered as live CPU, memory and disk figures. The frontend does not compute quotas, does not generate Compose, and does not estimate model size.

### Backend

The backend is the policy engine. On each request it asks Authentication to validate the token, then checks that the caller's tier and permissions allow the action on the named resource. For deploy it loads the Compute Group and Storage Group, rejects unknown or unauthorised groups, checks quota, generates Compose, and calls the engine. If the engine does not answer, the backend stores a draft and returns 503 with the draft identifier. For LLM spawn it ensures Ollama, estimates requirements, compares them with the Compute Group, checks the port, pulls, starts, and registers the instance. For Storage Groups it creates or binds the host directory and tracks used bytes. For Compute Groups it compares requested limits with host hardware before saving.

### Authentication System

Authentication owns credentials, password hashes, tiers and permission records. Login returns a token plus `userId` and `tier`. Validate returns the same identity pair or 401. User administration endpoints are Tier 1 only. Permission checks used by the backend may be answered from the user record: whether this user may use this Compute Group, this Storage Group, this container, or this LLM instance. Authentication does not deploy containers and does not start models.

### Container engine adapter

The backend speaks the Docker-compatible API used by Docker and by Podman's compatible socket. Create, start, stop and delete are engine operations. SysMon records its own container identifier, owner, groups and status so that the console can list resources even when it also needs the engine's native id. Engine errors are translated into SysMon error bodies. The adapter does not decide policy.

### Ollama adapter

The backend ensures the runtime exists, pulls a model for a HuggingFace reference, starts a server on a chosen port with context length and GPU layer settings, and stops or restarts that server. The frontend never calls Ollama. If install, pull or start fails, the adapter reports failure and the backend marks the instance failed rather than publishing an endpoint.

## 3.3 How the four modules cooperate

A typical governed deploy uses all four product modules even when the operator only clicked Deploy on the Containers screen. Authentication proves who is calling. Compute Groups decide how much CPU, RAM and GPU the container may take. Storage Groups decide where persistent files may live and whether there is room. The container module turns those decisions into a Compose document and an engine call. The LLM module reuses Authentication and Compute Groups, and may later reuse Storage Groups for model caches. That reuse is the reason the specification insists on one identifier style, one error body and one permission vocabulary.

<div class="note">Fail closed is a structural rule, not a slogan. If Authentication cannot validate the token, the backend stops. If a group cannot be loaded, the backend stops. If a quota or a Compute Group check fails, the backend stops. If the engine or Ollama fails, the backend reports failure or a draft. It does not return 201 for a workload that is not running.</div>

# 4. Key business objects

Business objects are the nouns that more than one module must agree on. Their identifiers travel in URLs and JSON. Their lifecycles are the state diagrams in this section and in Appendix A.

## 4.1 User

A User has a stable UUID, a username, a password hash, a tier and a status. Permissions are a list of grants. A new user is Active and empty of grants. Deletion is a confirmed, password-checked transition, not a silent row removal from the UI. The account lifecycle includes creation, active use, permission change, and deletion. Managing access is itself a small state machine: select user, select resource, edit grants, confirm or cancel.

| Field | Type | Meaning |
| --- | --- | --- |
| id | UUID | Stable user identifier |
| username | string | Login name, unique |
| tier | integer 1..3 | 1 is highest authority |
| status | string | ACTIVE or DISABLED |
| permissions | array | Grants scoped to a resource and an action |

<div class="pair">
<figure class="diagram">
  <img src="diagrams/state_user_account_lifecycle.svg" alt="User account lifecycle"/>
  <figcaption>Figure 16. User account lifecycle.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/state_state_managing_user_access.svg" alt="Managing user access states"/>
  <figcaption>Figure 17. States while managing user access.</figcaption>
</figure>
</div>

The account diagram shows that deletion is pending until confirmation succeeds. The access diagram shows that a permission change is not applied while the administrator is still choosing the user, the resource type, or the grant. Cancel returns to the previous stable state. Those two diagrams are the reason the API uses an explicit deletion endpoint and a permissions patch, rather than treating access as an informal UI flag.

## 4.2 Compute Group

A Compute Group is a named resource profile. It is the policy object consumed by both container deploy and LLM spawn. A container is capped by the group: the backend writes the limits into Compose. A model must fit inside the group: the backend estimates needs and refuses spawn on overflow. The lifecycle is Drafting, Active, Updating, DeletionPending, Deleted. Invalid limits return to the previous stable state. Delete while in use returns to Active.

| Field | Type | Meaning |
| --- | --- | --- |
| computeGroupId | UUID | Stable identifier |
| name | string | Unique display name, for example Basic Compute Group |
| cpuCores | integer | Maximum CPU cores for a consumer of this group |
| ramBytes | integer | Maximum RAM in bytes |
| gpuCount | integer | Number of GPUs the group may use; 0 means none |
| status | string | ACTIVE or INACTIVE |
| createdAt | date | Creation date |

Checkpoint 1 used `maxCpuCores`, `maxMemoryGb` and `allowGpu`. The final contract uses `cpuCores`, `ramBytes` and `gpuCount`. Implementers should treat those OpenAPI names as canonical.

<figure class="diagram fit">
  <img src="diagrams/state_compute_group_lifecycle.svg" alt="Compute Group lifecycle"/>
  <figcaption>Figure 18. Compute Group lifecycle. Active is the steady state. Rejected edits keep the old limits. Delete while in use returns to Active.</figcaption>
</figure>

## 4.3 Storage Group

A Storage Group is a named storage policy: an approved host path and a quota. Deploy maps container volumes to a subdirectory of `hostPath`. The backend tracks `usedBytes` so that the console can show free capacity and so that deploy can refuse overflow. Status IN_USE means at least one volume or assignment still depends on the group.

| Field | Type | Meaning |
| --- | --- | --- |
| storageGroupId | UUID | Stable identifier |
| name | string | Unique display name |
| hostPath | string | Approved absolute directory on the host |
| quotaBytes | integer | Maximum bytes the group may hold |
| usedBytes | integer | Currently accounted usage |
| status | string | ACTIVE or IN_USE |
| createdAt | date | Creation date |

## 4.4 Container and Compose deployment

A Container is the SysMon record of a workload on Docker or Podman. It stores the image, engine, owner, attached groups and status. CREATED, RUNNING and EXITED follow the engine. DRAFT means SysMon kept the Compose document because the engine was unreachable. FAILED means create or start did not succeed. A ComposeDeployment is the generated or pasted document plus the engine type. It is the hand-off object between policy and the engine adapter.

| Field | Type | Meaning |
| --- | --- | --- |
| containerId | string | SysMon identifier, also used in API paths |
| name | string | Operator-facing name |
| image | string | Image reference, for example mysql:8.4 |
| engine | docker or podman | Target engine |
| computeGroupId | UUID | Group whose limits were applied |
| storageGroupId | UUID | Group whose path and quota were applied |
| status | string | CREATED, RUNNING, EXITED, DRAFT, FAILED |

## 4.5 LLM instance

An LLM instance is a registered Ollama server owned by SysMon. It records the HuggingFace repository, context length, GPU layers, port, Compute Group and endpoint. The lifecycle is RuntimeCheck, Installing if needed, Configuring, Validating, Starting, Running, Stopping, Stopped, or Failed. Running is the only happy steady state that publishes an endpoint. Governance failures and runtime failures both end in Failed, which keeps the console honest.

| Field | Type | Meaning |
| --- | --- | --- |
| llmId | string | Stable instance identifier |
| name | string | Operator-facing name |
| modelRepo | string | HuggingFace repository reference |
| contextLength | integer | Context window requested for the server |
| gpuLayers | integer | Layers offloaded to GPU |
| port | integer | Host port the server listens on |
| computeGroupId | UUID | Group used for the fit check |
| endpoint | string | URL clients use, for example http://localhost:11434 |
| status | string | STARTING, RUNNING, STOPPED, FAILED |

<figure class="diagram fit">
  <img src="diagrams/state_llm_server_lifecycle.svg" alt="LLM server lifecycle"/>
  <figcaption>Figure 19. LLM instance lifecycle, including install, validation, start, stop, restart and failure.</figcaption>
</figure>

## 4.6 Permission and telemetry event

A Permission is a grant: resource type, resource id, action, and whether it is allowed. Telemetry is not a stored business document in the first version; it is a stream of events with timestamp, CPU percent, memory bytes and disk bytes. The frontend treats the latest event as the live view of a container.

These objects stay cohesive with the functionality in Section 2. US1 creates and constrains a Compute Group. US2 creates and constrains a Storage Group. US3 and US4 create a Container through a ComposeDeployment. US5 and UC9 create and manage an LLM instance. US6 creates a User and edits Permissions. No module invents a parallel noun for the same idea.

# 5. Communication scenarios

Several groups will implement this surface. The rules below are therefore normative. Sequence diagrams in this section show the same exchanges with participants and status codes.

## 5.1 Shared rules

- Transport is HTTPS. The style is REST over HTTP, JSON bodies, UTF-8.
- Every authenticated call sends `Authorization: Bearer <token>`.
- Successful validation yields `{ userId, tier }`.
- List endpoints return a JSON array, not a paginated envelope.
- Create returns 201 and the created object. Delete returns 204.
- Error body is `{ code, message }`, plus `field` on 422, plus `details` when a draft id or similar extra fact is needed.
- Create may send `Idempotency-Key` so a retried POST does not deploy twice.
- Checks run in a fixed order and stop at the first failure: token, tier or permission, existence, validation, conflict, then the side effect.

Checkpoint 3 OpenAPI drafts placed some create fields in headers. Sequence diagrams already showed JSON bodies. The final contract uses JSON bodies. Path names, status codes and response objects stay aligned with those drafts. The Checkpoint 3 YAML under `Task3/OpenAPI_yaml/` remains the historical draft. The files under `Task5/openapi/` are the implementation contract.

## 5.2 Message sequences

### Login and validation

The frontend posts username and password to `/v1/auth/login`. On success it stores the token. Before any privileged backend work, the backend calls `GET /v1/auth/validate`. Happy path: 200 and `{userId, tier}`. Abnormal path: 401.

<figure class="diagram fit">
  <img src="diagrams/sequence_01_login_credentials.svg" alt="Login sequence"/>
  <figcaption>Figure 20. Login and credential validation. The frontend talks to Authentication for login. Later backend work revalidates the bearer token.</figcaption>
</figure>

### User creation, deletion and access

Tier 1 lists users with `GET /v1/users`, creates with `POST /v1/users`, reads one user, patches tier, patches permissions, and deletes with `POST /v1/users/{userId}/deletion` plus the administrator password. Abnormal codes are 401, 403, 404, 409 and 422 as shown on the sequence diagrams. Cancel on the confirmation screen sends no delete request.

<div class="pair seq">
<figure class="diagram">
  <img src="diagrams/sequence_user_creation.svg" alt="User creation sequence"/>
  <figcaption>Figure 21. User creation. Happy path returns 201. Duplicate username returns 409. Invalid data returns 422.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/sequence_user_deletion.svg" alt="User deletion sequence"/>
  <figcaption>Figure 22. User deletion with password confirmation. Cancel sends no request. Self-delete and last Tier 1 delete return 409.</figcaption>
</figure>
</div>

### Container deployment

The frontend first loads assigned Compute Groups and Storage Groups. Deploy is `POST /v1/containers` with image, engine, group ids and volumes, or with a Compose document. The backend validates, injects limits and paths, generates Compose, creates and starts through the engine, and returns 201. The frontend then opens `GET /v1/containers/{containerId}/telemetry` as Server-Sent Events. Abnormal paths: 401, 403, 404, 422, 409 for quota, 503 for engine timeout with a saved draft.

<figure class="diagram tall">
  <img src="diagrams/sequence_container_deployment.svg" alt="Container deployment sequence"/>
  <figcaption>Figure 23. Sequence: container deployment. The frontend loads groups, posts the deploy body, the backend validates the token, applies policy, talks to the engine, and then streams telemetry. The alt fragments are the normative abnormal paths.</figcaption>
</figure>

This sequence is the one other groups must match when they implement deploy. The frontend is only a client. Authentication only answers validate. The engine only creates and starts. All policy sits in the backend between those calls. The telemetry loop is part of the success path, not an optional extra after a 201. If the engine times out, the backend saves a draft and returns 503 with the draft id in `details`. That is how SysMon avoids reporting a running container that does not exist.

### Container management

List, stop and delete follow the same auth chain. Stop of a container that is not running returns 409. Engine unreachable returns 503. Delete stops the container if needed, removes it from the engine, drops the SysMon record and ends the telemetry stream.

### Compute Group management

List, create, patch and delete. Create body: `{ name, cpuCores, ramBytes, gpuCount }`. Limits above host hardware return 422. Duplicate name returns 409. Delete while assigned or deployed returns 409.

### Storage Group management

Create body: `{ name, quotaBytes }`. The response includes the bound `hostPath`. Quota above free disk returns 422. Quota below current usage returns 409. Delete while in use returns 409.

### LLM spawn and instance management

Spawn is `POST /v1/llms` with model repository, context length, GPU layers, port and Compute Group. The backend ensures Ollama, validates the group, checks the port, pulls, starts and returns 201 with endpoint. Install failure is 503. Group or port conflict is 409. Pull or start failure is 502. List, stop and restart follow. Cancelled stop sends no request. Wrong state returns 409. Ollama failure on stop or restart returns 502.

## 5.3 Server endpoints

| Method and path | Who | Success | Main errors |
| --- | --- | --- | --- |
| POST /v1/auth/login | Anyone with credentials | 200 token, userId, tier | 401 |
| GET /v1/auth/validate | Backend or any bearer | 200 userId, tier | 401 |
| GET /v1/users | Tier 1 | 200 array | 401, 403 |
| POST /v1/users | Tier 1 | 201 user | 401, 403, 409, 422 |
| GET /v1/users/{userId} | Tier 1 | 200 user | 401, 403, 404 |
| PATCH /v1/users/{userId} | Tier 1 | 200 user | 401, 403, 404, 409, 422 |
| PATCH /v1/users/{userId}/permissions | Tier 1 | 200 grants | 401, 403, 404, 422 |
| POST /v1/users/{userId}/deletion | Tier 1 | 204 | 401, 403, 404, 409, 422 |
| GET /v1/compute-groups | Authenticated, filtered by permission | 200 array | 401, 403 |
| POST /v1/compute-groups | Tier 1 or 2 | 201 group | 401, 403, 409, 422 |
| PATCH /v1/compute-groups/{id} | Tier 1 or 2 | 200 group | 401, 403, 404, 422 |
| DELETE /v1/compute-groups/{id} | Tier 1 or 2 | 204 | 401, 403, 404, 409 |
| GET /v1/storage-groups | Authenticated, filtered by permission | 200 array | 401, 403 |
| POST /v1/storage-groups | Tier 1 or 2 | 201 group | 401, 403, 409, 422 |
| PATCH /v1/storage-groups/{id} | Tier 1 or 2 | 200 group | 401, 403, 404, 409, 422 |
| DELETE /v1/storage-groups/{id} | Tier 1 or 2 | 204 | 401, 403, 404, 409 |
| GET /v1/containers | Authenticated, filtered | 200 array | 401, 403 |
| POST /v1/containers | Caller with create and group use | 201 container | 401, 403, 404, 409, 422, 503 |
| GET /v1/containers/{id} | Caller with see | 200 container | 401, 403, 404 |
| POST /v1/containers/{id}/stop | Caller with use or modify | 200 container | 401, 403, 404, 409, 503 |
| DELETE /v1/containers/{id} | Caller with delete | 204 | 401, 403, 404, 503 |
| GET /v1/containers/{id}/telemetry | Caller with see | 200 SSE | 401, 403, 404 |
| GET /v1/llms | Authenticated, filtered | 200 array | 401, 403 |
| POST /v1/llms | Caller with spawn and group use | 201 llm | 401, 403, 404, 409, 422, 502, 503 |
| GET /v1/llms/{id} | Caller with see | 200 llm | 401, 403, 404 |
| POST /v1/llms/{id}/stop | Caller with use or modify | 200 llm | 401, 403, 404, 409, 502 |
| POST /v1/llms/{id}/restart | Caller with use or modify | 200 llm | 401, 403, 404, 409, 502 |

## 5.4 Data types within messages

Identifiers are UUID strings for users and groups. Container and LLM identifiers are strings and may be UUID or engine-native ids wrapped by SysMon. Byte quantities are integers. Dates are ISO dates. Timestamps are ISO date-times. Enumerations are uppercase strings in JSON.

```json
{
  "computeGroupId": "9a4e2b61-7c03-4f58-b1d9-0e6a3c5f8d27",
  "name": "Basic Compute Group",
  "cpuCores": 2,
  "ramBytes": 4294967296,
  "gpuCount": 0,
  "status": "ACTIVE",
  "createdAt": "2026-12-01"
}
```

```json
{
  "modelRepo": "meta-llama/Llama-3.2-3B-Instruct",
  "contextLength": 8192,
  "gpuLayers": 32,
  "port": 11434,
  "computeGroupId": "9a4e2b61-7c03-4f58-b1d9-0e6a3c5f8d27"
}
```

```json
{
  "code": 409,
  "message": "Model exceeds Compute Group limits",
  "details": { "requiredRamBytes": 8589934592, "allowedRamBytes": 4294967296 }
}
```

Telemetry events use `{ timestamp, cpuPercent, memoryBytes, diskBytes }`. Permission patches send `{ permissions: [permission, ...] }`. Deletion sends `{ adminPassword }`. Error `code` repeats the HTTP status so that logs and UI banners can use one field.

Engine-side messages stay on the engine's own API, for example `POST /containers/create` and `POST /containers/{Id}/start`. Those calls are internal to the backend adapter. Other implementation groups should not call the engine from the frontend.

# Appendix A. Remaining diagrams

The figures below complete the Checkpoint 1 to 3 set. Each one is accompanied by the behaviour a reviewer should read from it. Diagrams already shown in Sections 2 to 5 are not repeated.

## A.1 Use case overviews

<div class="pair">
<figure class="diagram">
  <img src="diagrams/user_management.svg" alt="User management overview"/>
  <figcaption>Figure A1. User management overview: access changes and confirmed deletion.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/compute_groups_management.svg" alt="Compute Group management overview"/>
  <figcaption>Figure A2. Compute and Storage Group management overview.</figcaption>
</figure>
</div>

These two overview diagrams collect the administrator journeys that the detailed use-case figures split apart. User management joins grant, revoke and delete. Group management joins validate, apply and begin a new configuration. They are kept because they were produced with the Checkpoint 1 set and still match US1, US2 and US6.

## A.2 Activity diagrams

<figure class="diagram fit">
  <img src="diagrams/activity_spawn_llm.svg" alt="Spawn LLM activity"/>
  <figcaption>Figure A3. Activity: spawn LLM server, including install failure, Compute Group rejection, port conflict and start failure.</figcaption>
</figure>

Spawn is a longer activity than container deploy because the runtime itself may be missing. The first decision is whether Ollama exists. Only after install success does SysMon estimate model needs and compare them with the Compute Group. A port check follows. Start failure is a separate exit from validation failure, so the console can tell a policy refusal from a runtime refusal.

<figure class="diagram wide">
  <img src="diagrams/activity_compute_group_management.svg" alt="Compute Group management activity"/>
  <figcaption>Figure A4. Activity: Compute Group create, modify and delete, including invalid limits and in-use delete.</figcaption>
</figure>

<div class="pair">
<figure class="diagram">
  <img src="diagrams/activity_user_creation.svg" alt="User creation activity"/>
  <figcaption>Figure A5. Activity: user creation.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/activity_user_deletion.svg" alt="User deletion activity"/>
  <figcaption>Figure A6. Activity: user deletion.</figcaption>
</figure>
</div>

<figure class="diagram fit">
  <img src="diagrams/activity_activity_managing_user_access.svg" alt="Managing user access activity"/>
  <figcaption>Figure A7. Activity: managing user access, including object visibility, modify and delete paths.</figcaption>
</figure>

User creation is short on purpose: collect identity fields, reject a taken name or invalid data, otherwise create an account with no grants. User deletion adds the administrator password and the two safety refusals. Access management branches by object type, then by whether the administrator is changing visibility, modifying, or deleting. Those branches are the UI counterpart of the permission actions SEE, MODIFY and DELETE.

## A.3 Sequence diagrams

Checkpoint 3 stored both numbered working copies and later named copies for three user flows. Both are included. Where the later copy adds participants or message text, implementers should follow the later copy. The numbered copy remains part of the submitted set.

<div class="pair seq">
<figure class="diagram">
  <img src="diagrams/sequence_02_create_user.svg" alt="Create user working copy"/>
  <figcaption>Figure A8. User creation, Checkpoint 3 numbered working copy.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/sequence_03_delete_user.svg" alt="Delete user working copy"/>
  <figcaption>Figure A9. User deletion, Checkpoint 3 numbered working copy.</figcaption>
</figure>
</div>

The access sequence is the communication form of US6 and UC4. Listing users and reading one user are safe reads. Changing tier or permissions is a patch. The backend, not the frontend, verifies that the target resource exists. A missing resource is 404. An invalid grant is 422. A caller who is not Tier 1 is 403.

<div class="pair tallseq">
<figure class="diagram">
  <img src="diagrams/sequence_04_manage_access.svg" alt="Manage access numbered sequence"/>
  <figcaption>Figure A10. Managing user access, Checkpoint 3 numbered working copy.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/sequence_managing_user_access.svg" alt="Managing user access sequence"/>
  <figcaption>Figure A11. Managing user access. The backend checks that the chosen compute group, storage group or container exists before permissions are changed.</figcaption>
</figure>
</div>

Container management reuses the same validation chain as deploy. Stop is not idempotent success when the container is already stopped: that case is 409, so the console does not pretend a state change happened. Delete removes the engine object and the SysMon record. If the engine does not answer, the API returns 503 and the record stays, because a missing engine reply is not proof that the container is gone.

The two group sequences are intentionally parallel. Both list only what the caller may see. Both create only after tier, uniqueness and capacity checks. Compute capacity is host CPU, RAM and GPU. Storage capacity is free disk against the requested quota. Both refuse delete while the group is still in use. The difference that implementers must not blur is the unit: Compute Groups speak in cores, bytes of RAM and GPU count; Storage Groups speak in quota bytes and a bound host path.

<div class="pair tallseq">
<figure class="diagram">
  <img src="diagrams/sequence_container_management.svg" alt="Container management sequence"/>
  <figcaption>Figure A12. Container list, stop and delete.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/sequence_compute_group_management.svg" alt="Compute Group management sequence"/>
  <figcaption>Figure A13. Compute Group list, create, modify and delete.</figcaption>
</figure>
</div>

<div class="pair tallseq">
<figure class="diagram">
  <img src="diagrams/sequence_storage_group_management.svg" alt="Storage Group management sequence"/>
  <figcaption>Figure A14. Storage Group list, create, modify and delete.</figcaption>
</figure>
<figure class="diagram">
  <img src="diagrams/sequence_spawn_llm.svg" alt="Spawn LLM sequence"/>
  <figcaption>Figure A15. Spawn LLM server, including Ollama install, Compute Group check and port check.</figcaption>
</figure>
</div>

Spawn is the LLM counterpart of container deployment. The Ollama runtime plays the role that the container engine plays for workloads, with one extra step: the runtime may need to be installed. Manage instances is the counterpart of container stop and delete, except that restart is a first-class operation because a stopped model server is expected to come back with the same port and parameters.

<figure class="diagram tall">
  <img src="diagrams/sequence_manage_llm_instances.svg" alt="Manage LLM instances sequence"/>
  <figcaption>Figure A16. List, stop and restart LLM instances.</figcaption>
</figure>

# Appendix B. OpenAPI specifications

The files in [`openapi/`](./openapi/) are the machine-readable form of Section 5. Shared schemas live in `components.yaml`. Create and update operations use JSON bodies. The summaries below are the contract implementers should code against. Where a YAML draft and this appendix disagree on field location, this appendix and the sequence diagrams win: bodies are JSON, lists are arrays, errors use the shared error objects.

## B.1 Shared components

`components.yaml` defines Bearer authentication and the shared objects:

- `user`: `{ id, username, tier, status, permissions[] }`
- `permission`: `{ id, isAllowed, resourceType, resourceId, actions[] }`
- `compute-group`: `{ computeGroupId, name, cpuCores, ramBytes, gpuCount, status, createdAt }`
- `storage-group`: `{ storageGroupId, name, hostPath, quotaBytes, usedBytes, status, createdAt }`
- `container`: `{ containerId, name, image, engine, owner, computeGroupId, storageGroupId, status }`
- `container-create`: Visual Builder fields, or `composeYaml` for the advanced path
- `llm`: `{ llmId, name, modelRepo, contextLength, gpuLayers, port, computeGroupId, endpoint, status }`
- `llm-create`: `{ name?, modelRepo, contextLength, gpuLayers, port, computeGroupId }`
- `telemetry-event`: `{ timestamp, cpuPercent, memoryBytes, diskBytes }`
- `GeneralError`: `{ code, message, details? }`
- `DataInvalidError`: `{ code, field, message }`

Permission `resourceType` is one of `CONTAINER`, `COMPUTE_GROUP`, `STORAGE_GROUP`, `LLM`. Permission `actions` are drawn from `SEE`, `USE`, `MODIFY`, `DELETE`, `CREATE`.

## B.2 Authentication

File: `openapi/auth.yaml`

| Call | Body | Success | Errors |
| --- | --- | --- | --- |
| POST /v1/auth/login | `{ username, password }` | 200 `{ token, userId, tier }` | 401 |
| GET /v1/auth/validate | none; bearer header | 200 `{ userId, tier }` | 401 |

Login is the only unauthenticated write. Validate is called by the backend on every authorised operation and may also be called by any bearer that wants to confirm a session.

## B.3 Users

File: `openapi/users.yaml`

| Call | Body | Success | Errors |
| --- | --- | --- | --- |
| GET /v1/users | none | 200 `[user]` | 401, 403 |
| POST /v1/users | `{ username, password, tier }` | 201 user | 401, 403, 409, 422 |
| GET /v1/users/{userId} | none | 200 user | 401, 403, 404 |
| PATCH /v1/users/{userId} | `{ tier?, status? }` | 200 user | 401, 403, 404, 409, 422 |
| PATCH /v1/users/{userId}/permissions | `{ permissions: [permission] }` | 200 `{ userId, permissions }` | 401, 403, 404, 422 |
| POST /v1/users/{userId}/deletion | `{ adminPassword }` | 204 | 401, 403, 404, 409, 422 |

All user administration calls are Tier 1. A new user has an empty permission list. Deletion is a POST rather than a DELETE because it carries the administrator password. 409 covers a taken username, a self-delete, and a change that would remove the last Tier 1 account.

## B.4 Compute Groups

File: `openapi/compute-groups.yaml`

| Call | Body | Success | Errors |
| --- | --- | --- | --- |
| GET /v1/compute-groups | none | 200 `[compute-group]` | 401, 403 |
| POST /v1/compute-groups | `{ name, cpuCores, ramBytes, gpuCount }` | 201 compute-group | 401, 403, 409, 422 |
| PATCH /v1/compute-groups/{computeGroupId} | any of name, cpuCores, ramBytes, gpuCount | 200 compute-group | 401, 403, 404, 409, 422 |
| DELETE /v1/compute-groups/{computeGroupId} | none | 204 | 401, 403, 404, 409 |

Create and modify are Tier 1 or Tier 2. 422 means invalid data or limits above host hardware. 409 means a duplicate name, or delete while users or deployments still use the group. The list is filtered by permission, so a Tier 3 caller sees only assigned groups.

## B.5 Storage Groups

File: `openapi/storage-groups.yaml`

| Call | Body | Success | Errors |
| --- | --- | --- | --- |
| GET /v1/storage-groups | none | 200 `[storage-group]` | 401, 403 |
| POST /v1/storage-groups | `{ name, quotaBytes }` | 201 storage-group, including hostPath | 401, 403, 409, 422 |
| PATCH /v1/storage-groups/{storageGroupId} | `{ name?, quotaBytes? }` | 200 storage-group | 401, 403, 404, 409, 422 |
| DELETE /v1/storage-groups/{storageGroupId} | none | 204 | 401, 403, 404, 409 |

The client does not choose an arbitrary host path. The backend binds `hostPath` and returns it. 422 means invalid data or a quota above free disk. 409 means a duplicate name, a quota below `usedBytes`, or delete while the group is in use.

## B.6 Containers

File: `openapi/containers.yaml`

| Call | Body | Success | Errors |
| --- | --- | --- | --- |
| GET /v1/containers | none | 200 `[container]` | 401, 403 |
| POST /v1/containers | Visual Builder fields, or `composeYaml` | 201 container | 401, 403, 404, 409, 422, 503 |
| GET /v1/containers/{containerId} | none | 200 container | 401, 403, 404 |
| POST /v1/containers/{containerId}/stop | none | 200 container | 401, 403, 404, 409, 503 |
| DELETE /v1/containers/{containerId} | none | 204 | 401, 403, 404, 503 |
| GET /v1/containers/{containerId}/telemetry | none | 200 `text/event-stream` | 401, 403, 404 |

A Visual Builder body contains `name`, `image`, `engine`, `computeGroupId`, `storageGroupId` and `volumes[]` with `containerPath` and `relativePath`. The advanced body contains `engine` and `composeYaml`, and may still attach groups so that limits and path rules apply. Create may send `Idempotency-Key`. Quota overflow is 409. An unreachable engine is 503 with `details.draftId`. Stop of a container that is not running is 409. Telemetry events are `telemetry-event` objects on the event stream.

## B.7 LLMs

File: `openapi/llms.yaml`

| Call | Body | Success | Errors |
| --- | --- | --- | --- |
| GET /v1/llms | none | 200 `[llm]` | 401, 403 |
| POST /v1/llms | `{ name?, modelRepo, contextLength, gpuLayers, port, computeGroupId }` | 201 llm | 401, 403, 404, 409, 422, 502, 503 |
| GET /v1/llms/{llmId} | none | 200 llm | 401, 403, 404 |
| POST /v1/llms/{llmId}/stop | none | 200 llm | 401, 403, 404, 409, 502 |
| POST /v1/llms/{llmId}/restart | none | 200 llm | 401, 403, 404, 409, 502 |

`modelRepo` is a HuggingFace repository reference. `gpuLayers` is the number of layers offloaded to the GPU. 409 means the model exceeds the Compute Group or the port is already in use. 503 means Ollama install failed. 502 means pull, start, stop or restart failed against Ollama. A successful spawn returns the instance including `endpoint`.

## B.8 Example bodies

Create Compute Group:

```json
{
  "name": "Basic Compute Group",
  "cpuCores": 2,
  "ramBytes": 4294967296,
  "gpuCount": 0
}
```

Deploy from the Visual Builder:

```json
{
  "name": "database_1",
  "image": "mysql:8.4",
  "engine": "docker",
  "computeGroupId": "9a4e2b61-7c03-4f58-b1d9-0e6a3c5f8d27",
  "storageGroupId": "3c1a7e90-2b44-4d18-9f01-6a8e5c2d7b10",
  "volumes": [
    { "containerPath": "/var/lib/mysql", "relativePath": "database_1" }
  ]
}
```

Engine timeout:

```json
{
  "code": 503,
  "message": "Container engine did not answer",
  "details": { "draftId": "draft-1842" }
}
```

## B.9 Implementation notes for multiple groups

1. Do not invent alternate path prefixes. The versioned prefix is `/v1`.
2. Do not return a wrapper object for lists. Return a JSON array.
3. Do not let the frontend call Docker, Podman or Ollama.
4. Do not treat a draft or a failed spawn as success.
5. Use the field names in this appendix. If a Checkpoint 1 name differs, the OpenAPI name wins.
6. Keep error bodies uniform so the frontend can render one error component.
7. Send create and update fields as JSON bodies, not as custom headers.

## Closing

SysMon's final specification is a single governed path from a console action to a host runtime. Users, groups, containers and LLM instances are shared business objects. The backend is the only component that applies policy. The API in this document is the surface that implementation groups should share. The presentation and sample interface from Checkpoint 4 remain the visual companion to this text.
