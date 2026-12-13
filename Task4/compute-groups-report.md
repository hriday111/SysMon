# SysMon — Compute Groups | Checkpoint 4

### Slide 1 — Why do we need Compute Groups?

**Problem:** On a shared container host nothing limits a workload unless someone sets a limit: by default a container may use as much CPU and memory as the host's kernel allows. If each user sets (or forgets) resource flags by hand, administrators must keep reviewing deployment files, and a single runaway workload can slow down or bring down every other application sharing the host.

**Our solution:** A Compute Group is a named set of resource limits (CPU cores, RAM and GPUs) defined by a Tier 1 or 2 administrator. Authorized users select a group when configuring a container deployment instead of choosing limits themselves. SysMon validates the group against the host's hardware and injects its limits into the generated Compose file, so lower-tier users cannot raise them.

**Value proposition:** Make resource limits easy to define, assign and apply on shared infrastructure, so that one workload cannot starve the rest.

| Stakeholder | Benefit |
| --- | --- |
| Newer admin (Tier 3) | Pick a ready-made profile such as "Basic" without needing to understand container resource flags. |
| Administrator (Tier 1 or 2) | Define limits once, assign them through permissions and change them centrally. |
| Organization | Reduce outages caused by a single workload and make sure expensive resources such as GPUs are used deliberately, provided the container engine enforces the injected limits. |

Our example: Imagine our university has a server where several student teams run databases. A student's program should not be able to take all the CPU and memory just because it contains a bug. The administrator prepares a `Basic Compute Group` with 2 CPU cores and 4 GB of RAM and authorizes the student to use it. The student deploys with that group, while the administrator retains control over how much of the machine each workload may take.

### Slide 2 — How do we compare with existing tools?

| Tool | Resource management approach | Where SysMon aims to fit |
| --- | --- | --- |
| Docker / Podman and Compose | Limits (`--memory`, `--cpus`, `deploy.resources`) are optional settings written by whoever runs the container. Without them a container is unconstrained, and Docker notes that exhausting host memory can make the kernel kill processes. | Offer reusable, administrator-defined profiles applied automatically during deployment. |
| Kubernetes | ResourceQuota caps the total CPU, memory and GPU requests and limits in a namespace; requires a Kubernetes environment. | Target a smaller Docker-based environment without requiring adoption of Kubernetes. |
| Portainer | Memory, CPU and GPU settings are entered per container, in its advanced settings; the sources we checked describe no named profile assigned to admins. | Add named profiles that are assigned to admins and cannot be raised by them. |
| Cloud consoles (Azure, AWS) | Choose a size from a catalog. | Bring the same catalog-like experience to private hardware, without cloud cost or lock-in. |

SysMon does not invent the wheel anew: resource limits have existed in container engines for a long time. What we propose is another angle, the combination of administrator-defined compute groups, access permissions and validation within a guided deployment workflow. We make things run more smoothly while maintaining security.

**Transition to the usage examples:** “Now that we have established why resources need to be governed centrally, let's see what this looks like for an administrator and a newer application user.”

## Usage examples — extended user stories

The examples form one connected demonstration: a university team needs to run its PostgreSQL database without endangering the shared server. The sample group `Basic Compute Group` has 2 CPU cores, 4 GB of RAM and no GPU (US1). The examples assume that a group's limits apply to each deployment that uses it, as they are injected into that deployment's Compose file; confirm this scope with the final specification.

### Slide 3 — Example 1: Administrator prepares and manages compute groups

**User story:** As an administrator, I want to define and modify Compute Groups so that authorized users can deploy only within centrally managed resource limits.

**Scenario:** The administrator prepares the `Basic Compute Group` with 2 CPU cores and 4 GB of RAM and authorizes the student team to use it. Later, as the team's requirements grow, the administrator raises the limit to 4 cores.

**Main flow:**

1. Administrator opens Manage Groups and chooses Create New Compute Group.
2. Administrator supplies a name and the CPU, RAM and GPU limits, and saves the configuration.
3. SysMon checks the administrator's permissions and validates the limits against the host's hardware.
4. The valid group is saved as active; the administrator can authorize relevant users through the permission-management functionality.
5. The group is available for authorized deployment workflows.

**Alternative flow:** The administrator requests more CPU, RAM or GPUs than the host has, for example four GPUs on a machine with one. SysMon rejects the request and nothing is created or changed. Deleting a group that still has users or running deployments is rejected in the same way. Whether containers that are already running are restarted when their group's limits change is still an open question from US1.

**Acceptance criteria:** Valid groups are saved and listed with their limits; invalid changes leave the previous configuration unchanged; lower-tier users cannot create, edit or delete a group. The UI communicates whether an operation succeeded or failed.

**Business outcome:** The administrator manages resource policy in one place instead of editing each deployment individually.

### Slide 4 — Example 2: A student deploys an application within limits

**User story:** As a newer (Tier 3) admin, I want to select an authorized Compute Group for my container so that my application runs within agreed limits without me configuring resource flags.

**Scenario:** A student deploys PostgreSQL through the Visual Builder and selects `Basic Compute Group`. The generated Compose file carries a limit of 2 CPU cores and 4 GB of RAM.

**Main flow:**

1. User configures a container deployment and selects an authorized Compute Group.
2. SysMon validates permissions and the group.
3. SysMon generates a Compose configuration with the group's limits injected (`deploy.resources`).
4. The deployment is sent to the container engine (Docker or Podman).
5. The user operates the application; telemetry shows its CPU and memory usage staying within the limits.

**Alternative flow:** The user attempts to select a group they have no permission to use, or one that no longer exists. SysMon rejects the request before deployment. If the container engine is unavailable after successful Compose generation, the earlier workflow specifies saving the generated Compose as a draft rather than reporting a successful deployment.

**Acceptance criteria:** Only authorized groups are usable; the generated limits equal the group's and cannot be changed by the user; no successful deployment is reported if validation or the engine fails.

**Business outcome:** A user familiar with their own application, but not with container resource tuning, can deploy using a preconfigured profile.

### Slide 5 — Example 3: A workload does not fit its group

**User story:** As an admin, I want requests that exceed my Compute Group to be rejected so that no workload takes more than its assigned allocation.

**Scenario:** A student tries to start a large language model that needs more memory than `Basic Compute Group` allows. SysMon estimates the model's requirements and compares them with the group's CPU, RAM and GPU limits.

**Main flow:**

1. User chooses a model and the Compute Group to run it with.
2. SysMon estimates the model's resource requirements.
3. SysMon compares them with the group and determines that the model does not fit.
4. SysMon refuses the request with a conflict error; no server is started and running workloads are unaffected.
5. The user picks a smaller model, or an administrator with permission to use a larger group (or to raise the limits, if the host allows it) resolves the situation, and the user retries; SysMon revalidates against the current group.

**Acceptance criteria:** A model that exceeds the group is never started; existing workloads are unaffected; a retry uses the current group configuration.

**Business outcome:** The problem is identified before the host is put under strain, and the same group vocabulary governs both containers and models.

**Transition to technical specification:** “The user only sees a simple choice such as 'Basic' or 'GPU' and a clear result. Behind that interaction, SysMon must coordinate permissions, group configuration, host-capacity validation and the container engine.”

## Elements of technical specification

Use the following simplified diagrams to explain the feature. They are Mermaid blocks that can be rendered by GitHub or the [Mermaid Live Editor](https://mermaid.live/) and exported for presentation slides. They deliberately omit unrelated modules and utility classes. Proposed logical components and method names are illustrative, not canonical API or UML identifiers.

### Slide 6 — Use case overview: who can do what?

```mermaid
flowchart LR
    A[Administrator<br/>Tier 1 or 2]
    U[Authorized user<br/>any tier]
    subgraph S[SysMon — Compute Groups]
        C([Create compute group])
        M([Modify existing compute group])
        X([Delete compute group])
        P([Manage access permissions])
        D([Use group in deployment])
        V([Validate limits against host])
        Q([Validate permissions])
    end
    A --- C
    A --- M
    A --- X
    A --- P
    A --- D
    U --- D
    C -. includes .-> V
    M -. includes .-> V
    D -. includes .-> Q
```

**Key idea:** Managing groups is reserved for Tier 1 and 2 administrators, while every tier can use a group it has been permitted to use. Limits are validated against the host whenever a group is created or modified.

### Slide 7 — Simplified class diagram: how is the feature structured?

```mermaid
classDiagram
    class ComputeGroup {
        +id
        +name
        +cpuCores
        +ramBytes
        +gpuCount
    }
    class ComputeService {
        +validateLimits()
        +validatePermissions()
        +modifyGroup()
    }
    class ContainerConfig {
        +computeGroupId
    }
    class ComposeDeployment {
        +generate()
    }
    class LlmSpawn {
        +checkModelFits()
    }
    class Container
    ComputeService ..> ComputeGroup : validates and manages
    ContainerConfig --> ComputeGroup : selects
    ComposeDeployment ..> ContainerConfig : uses configuration
    ComposeDeployment ..> ComputeService : validates group
    ComposeDeployment ..> Container : deploys with limits
    LlmSpawn ..> ComputeGroup : model must fit
```

**Key idea:** `ComputeGroup` represents resource policy; `ComputeService` manages and validates it; deployment configuration and model spawning reference the selected group instead of carrying their own limits. `ComposeDeployment` injects the validated limits into the generated Compose file. The diagram does not specify persistence, exact field types or cardinalities beyond these logical relationships. Fields follow the `compute-group` schema of the OpenAPI draft, for example:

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

(Illustrative values; 4 GB written as 4 GiB in bytes.)

### Slide 8 — State diagram: lifecycle of a Compute Group

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Drafting : Create New Compute Group
    Drafting --> Drafting : setLimits(), reject if above host
    Drafting --> Active : createGroup()
    Drafting --> [*] : cancel

    Active --> Updating : modifyGroup()
    Updating --> Updating : setLimits(), reject if above host
    Updating --> Active : applyChanges() or cancel

    Active --> DeletionPending : deleteGroup()
    DeletionPending --> Active : cancel or group still in use
    DeletionPending --> Deleted : confirmDelete()
    Deleted --> [*]
```

**Key idea:** `Active` is the steady state; every rejected or cancelled change returns to `Active` with the old limits intact. This is a simplified version of the Compute Group state diagram from the earlier checkpoint.

### Slide 9 — Sequence diagram: creating a Compute Group

```mermaid
sequenceDiagram
    actor A as Administrator (Tier 1 or 2)
    participant FE as Client/UI
    participant BE as SysMon backend
    A->>FE: Enter name, CPU, RAM and GPU, click Create
    FE->>BE: POST /v1/compute-groups with name, cpuCores, ramBytes, gpuCount
    alt Token invalid
        BE-->>FE: 401 Unauthorized
    else Caller is not Tier 1 or 2
        BE-->>FE: 403 Forbidden
    else Data invalid or limits above host hardware
        BE-->>FE: 422 Unprocessable Entity
    else Name already taken
        BE-->>FE: 409 Conflict
    else All checks passed
        BE->>BE: Create the group as Active
        BE-->>FE: 201 Created
    end
    FE-->>A: Display result
```

The checks run in a fixed order and stop at the first failure, so nothing is created unless the limits are real. Paths and status codes follow the earlier checkpoint's message contract. Modifying and deleting a group follow the same pattern: `PATCH` answers `404` or `422` when the group is missing or the limits are invalid, and `DELETE` answers `409` while users or running deployments still use the group.

### Slide 10 — How a group limits a workload

```mermaid
flowchart TD
    G["Compute Group<br/>for example 2 cores, 4 GB, no GPU"]
    G --> D["Container deployment"]
    G --> L["LLM spawn"]
    D --> DC["Backend injects the limits into<br/>deploy.resources of the Compose file"]
    DC --> E["Engine runs the container<br/>within the limits"]
    L --> LC["Backend estimates the model's needs<br/>and compares them with the group"]
    LC -->|"fits"| LS["Ollama server starts"]
    LC -->|"does not fit"| LR["Spawn refused with 409"]
```

**Key idea:** One group, two consumers. A container is *capped* by the group; a model must *fit* inside it.

### Slide 11 — Backup: message shape and full diagrams

All calls carry `Authorization: Bearer token`. List calls return a JSON array; every failure carries an error body `{code, message}` (plus `field` for `422`).

| Operation | Contract | Who | Success | Key abnormal answers |
| --- | --- | --- | --- | --- |
| List | `GET /v1/compute-groups` | Authenticated admin | `200` + array | `401`, `403` |
| Create | `POST /v1/compute-groups` + `{name, cpuCores, ramBytes, gpuCount}` | Tier 1 or 2 | `201` + group | `403`, `422` (invalid data, or limits above host hardware), `409` (name taken) |
| Modify | `PATCH /v1/compute-groups/{computeGroupId}` + `{cpuCores, ramBytes, gpuCount}` | Tier 1 or 2 | `200` + group | `404`, `422` |
| Delete | `DELETE /v1/compute-groups/{computeGroupId}` | Tier 1 or 2 | `204` | `404`, `409` (assigned users or running deployments) |
| Use in deployment | `POST /v1/containers` + `{computeGroupId, ...}` | Admin with permission to use the group | `201` | `403`, `404` |
| Use in LLM spawn | `POST /v1/llms` + `{computeGroupId, ...}` | Admin with permission to use the group | `201` | `403`, `404`, `409` (model does not fit) |

Full versions of the diagrams in the repository:

| Artifact | Path |
| --- | --- |
| Use case — Compute Groups | `Task1/use_case_diagrams/compute_groups.svg` |
| Use case — Managing existing groups | `Task1/use_case_diagrams/management_compute.svg` |
| Activity — Compute Group management | `Task2/activity_diagrams/compute_group_management.svg` |
| Activity — Container deployment (limits injected) | `Task2/activity_diagrams/container_deployment.svg` |
| State — Compute Group lifecycle | `Task2/state_diagrams/compute_group_lifecycle.svg` |
| Sequence — Compute group management | `Task3/sequence_diagrams/compute_group_management.svg` |
| Sequence — Container deployment | `Task3/sequence_diagrams/container_deployment.svg` |
| Message schemas | `Task3/OpenAPI_yaml/compute-groups.yaml`, `Task3/OpenAPI_yaml/components.yaml` |

**Still to confirm before presenting:** whether running containers are restarted when their group's limits change and which minimum CPU and RAM values are allowed (both open questions from US1); whether a group's limits apply per deployment (assumed here) or as a pool shared by all deployments; and the possible values of the `status` field, which the OpenAPI draft does not define yet.

## Closing — why this matters

Compute Groups turn low-level resource configuration into an administrator-managed resource that authorized users can select during deployment. They bring together an approved set of limits, permissions and host validation in one workflow. The feature is valuable because it removes manual resource tuning for users while giving administrators more control over shared infrastructure.

**Closing line:** “With Compute Groups, users can focus on running their applications, while administrators remain responsible for how much of the machine each workload may take and who is allowed to use it.”

---

### Sources for the comparison table

- Docker — [Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/) (containers have no limits by default; `--memory` and `--cpus` cap them; host memory exhaustion triggers the kernel's OOM handling).
- Docker Compose — [Deploy specification](https://docs.docker.com/reference/compose-file/deploy/) (`resources.limits` for CPU and memory; `reservations.devices` for GPU).
- Kubernetes — [Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/) (`requests.cpu`, `limits.cpu`, `requests.memory`, `limits.memory`, and extended resources such as `requests.nvidia.com/gpu`).
- Portainer — [Advanced container settings](https://docs.portainer.io/user/docker/containers/advanced) (memory reservation and limit, CPU limit and GPU access, set per container).
