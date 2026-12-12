# SysMon — Storage Groups | Checkpoint 4





### Slide 1 — Why do we need Storage Groups?

**Problem:** On a shared Docker host, users need persistent storage for databases, applications and other container data. If each user manually configures host directories and storage limits, administrators must repeatedly check permissions, capacity and deployment configurations. A single workload consuming too much disk space can affect other applications sharing that host.

**Our solution:** A Storage Group represents an manned by and admin part of the system that manages host directory with a maximum disk usage (quota). Authorized users can select an existing group when configuring a container deployment instead of manually choosing arbitrary host paths. SysMon validates the selected storage configuration before generating the Docker Compose deployment.

**Value proposition:** Make persistent container storage easier to assign, safer to use and more predictable to manage on shared infrastructure.

| Stakeholder | Benefit |
| --- | --- |
| Application user | Select an approved storage location without needing to understand host filesystem configuration. |
| Administrator | Define storage boundaries, assign permissions and manage limits centrally. |
| Organization | Reduce avoidable deployment errors and the risk of workloads exhausting shared storage, provided runtime quotas are enforced. |

Our example : Imagine  WUT - our uni could have a server where several student teams run databases. A student should not need access to the entire filesystem just to persist their project data. The administrator prepares a Storage Group, sets its limit and authorizes the student to use it. The student can then deploy using that group, while the administrator retains control over storage allocation.

### Slide 2 — How do we compare with existing tools?

| Tool | Storage management approach | Where SysMon aims to fit |
| --- | --- | --- |
| Docker CLI / Compose | Volumes and bind mounts provide persistent storage; host paths and storage policy must be configured appropriately. | Offer a higher-level, preconfigured directory-and-quota abstraction integrated into deployment. |
| Kubernetes | PersistentVolumeClaims and namespace ResourceQuotas can limit requested storage; requires a Kubernetes environment. | Target a smaller Docker-based environment without requiring adoption of Kubernetes. |

SysMon does not invent the wheel anew things like  persistent storage or quotas have existed for a long time . what we do is we proposd  another angle which is  the combination of administrator-defined storage groups, access permissions and validation within a guided Docker deployment workflow.We make things run more smoothly whilt maintaining security .

**Transition to the usage examples:** “Now that we have established why storage needs to be managed centrally, let's see what this looks like for an administrator and a regular application user.”

## C. Usage examples — extended user stories

The examples form one connected demonstration: a university team needs persistent storage for its PostgreSQL database. The sample group `Student Projects` uses `/srv/sysmon/student-projects` and has a 50 GB limit. The numeric examples assume a shared quota per group and decimal GB; confirm the quota scope with the final specification.

### Slide 3 — Example 1: Administrator prepares and manages storage

**User story:** As an administrator, I want to define and modify Storage Groups so that authorized users can persist data within centrally managed storage boundaries.

**Scenario:** The administrator prepares the `Student Projects` group with a 50 GB quota and assigns access to the student team. Later, as the team's requirements grow, the administrator modifies the quota to 70 GB.

**Main flow:**

1. Administrator opens Storage Groups and enters or selects the group configuration.
2. Administrator supplies a name, approved host directory and quota, and saves the configuration.
3. SysMon checks the administrator's permissions and validates the configuration.
4. The valid configuration is applied; the administrator can authorize relevant users through the permission-management functionality.
5. The group is available for authorized deployment workflows.

**Alternative flow:** An administrator tries to reduce the 50 GB limit to 20 GB when the group already contains 30 GB. A proposed safe validation policy rejects this change and retains the old configuration. Changing an in-use path or deleting an in-use group should similarly be blocked unless a safe migration/removal policy exists(this is theory in our cases it will just always be rejected) --it might be nice to add now that i think about it-- WAŻNE!!!.

**Acceptance criteria:** Valid group changes are saved; invalid changes leave the previous configuration unchanged; unauthorized users cannot modify the group. The UI communicates whether an operation succeeded or failed.

**Business outcome:** The administrator manages storage policy in one place instead of editing each user's deployment individually.

### Slide 4 — Example 2: A student deploys an application with persistent data

**User story:** As a regular user, I want to select an authorized Storage Group for my container so that application data persists without manually configuring host directories.

**Scenario:** A student deploys PostgreSQL and selects `Student Projects`. The group's assigned host directory is used for persistent database files (illustrative container path: `/var/lib/postgresql/data` for PostgreSQL 17).

**Main flow:**

1. User configures a container deployment and selects an authorized Storage Group.
2. SysMon validates permissions and the storage quota/configuration.
3. SysMon generates a Docker Compose configuration mapping persistent data to the group's assigned directory (or an appropriate subdirectory).
4. The deployment is sent to the Docker engine.
5. The user operates the application; persistent data remains in its mapped directory when the container is recreated with the same mount.

**Alternative flow:** The user attempts to select a group for which they have no permission. SysMon rejects the request before deployment. If the Docker engine is unavailable after successful Compose generation, the earlier project workflow specifies saving the generated Compose as a draft rather than reporting successful deployment.

**Acceptance criteria:** Only authorized groups are usable; the generated mapping stays within the approved storage location; no successful deployment is reported if validation or the engine fails.

**Business outcome:** A user familiar with their own application, but not host storage administration, can deploy using preconfigured storage.

### Slide 5 — Example 3: Storage capacity is exhausted

**User story:** As an admin, I would lie to make  deployments that violate storage policy to be rejected so that a workload does not consume storage beyond its assigned allocation.

**Scenario:** Before the quota increase, `Student Projects` has a 50 GB limit and has consumed 48 GB. A deployment needs a further 5 GB of known storage allocation, exceeding the remaining 2 GB. If the requested amount cannot be estimated, the full quota and runtime enforcement remain essential.

**Main flow:**

1. User requests a deployment with the group.
2. SysMon checks group capacity and determines that the requested allocation violates the quota.
3. SysMon stops Compose generation and notifies the administrator, as specified in the earlier deployment workflow; the user receives an appropriate failure response.
4. Administrator reviews the situation and, if justified, increases the quota or arranges safe cleanup.
5. User retries the deployment; SysMon revalidates the group.

**Acceptance criteria:** A known quota violation prevents deployment; the existing files are not automatically deleted; a retry uses the current configuration.

**Business outcome:** A storage problem is identified before an invalid deployment proceeds, giving administrators a chance to resolve it deliberately.


**Transition to technical specification:** “The user only sees a simple storage selection and a clear result. Behind that interaction, SysMon must coordinate permissions, group configuration, storage validation and Docker deployment.”

## D. Elements of technical specification

Use the following simplified diagrams to explain the feature. They are Mermaid blocks that can be rendered by GitHub or the [Mermaid Live Editor](https://mermaid.live/) and exported for presentation slides. They deliberately omit unrelated modules and utility classes. Proposed logical components and method names are illustrative, not canonical API or UML identifiers.

### Slide 6 — Use case overview: who can do what?

```mermaid
flowchart LR
    A[Administrator]
    U[Authorized user]
    subgraph S[SysMon — Storage Groups]
        C([Create storage group])
        M([Modify existing storage group])
        P([Manage access permissions])
        D([Use group in deployment])
        V([Validate group configuration])
        Q([Validate permissions and quota])
    end
    A --- C
    A --- M
    A --- P
    U --- D
    C -. includes .-> V
    M -. includes .-> V
    D -. includes .-> Q
```




### Slide 7 — Simplified class diagram: how is the feature structured?

```mermaid
classDiagram
    class StorageGroup {
        +id
        +name
        +directory
        +quotaBytes
    }
    class StorageService {
        +validateConfiguration()
        +validateQuota()
        +modifyGroup()
    }
    class ContainerConfig {
        +storageGroupId
    }
    class ComposeDeployment {
        +generate()
    }
    class Container
    StorageService ..> StorageGroup : validates and manages
    ContainerConfig --> StorageGroup : selects
    ComposeDeployment ..> ContainerConfig : uses configuration
    ComposeDeployment ..> StorageService : validates storage
    ComposeDeployment ..> Container : deploys
```

**Key idea:** `StorageGroup` represents storage policy; `StorageService` manages and validates it; deployment configuration references the selected group instead of relying on arbitrary user-defined host paths. `ComposeDeployment` integrates the validated storage mapping into the deployment. The diagram does not specify persistence, exact field types, associations or cardinalities beyond these logical relationships.


### Slide 8 — Sequence diagram: using a Storage Group in deployment

```mermaid
sequenceDiagram
    actor U as User
    participant UI as Client/UI
    participant B as SysMon backend
    participant S as StorageService
    participant D as Docker Engine
    U->>UI: Select group and request deployment
    UI->>B: Submit deployment configuration
    B->>S: Validate authorized group and quota
    S-->>B: Validation result
    alt Unauthorized group or invalid configuration
        B-->>UI: Reject request with reason
    else Quota exceeded
        B-->>UI: Reject deployment
        Note over B: Notify administrator
    else Storage approved
        B->>B: Generate Compose with persistent mount
        B->>D: Deploy configuration
        alt Docker engine available and deployment succeeds
            D-->>B: Success
            B-->>UI: Deployment successful
        else Docker engine unreachable
            B->>B: Save generated Compose as draft
            B-->>UI: Deployment not completed
        else Docker rejects deployment
            D-->>B: Failure
            B-->>UI: Report deployment failure
        end
    end
    UI-->>U: Display result
```

The participants represent the three communicating software components client, backend and Docker engine, with the storage service shown separately as a logical validation component. This does not imply that the storage service is a separate network process. Exact REST methods, schemas and error codes are intentionally omitted because the final checkpoint 3 contract was not verified.

## A. Closing — why this matters

Storage Groups turn low-level persistent storage configuration into an administrator-managed resource that authorized users can select during deployment. They bring together an approved storage location, permissions and a capacity policy in one workflow. The feature is valuable because it reduces manual configuration for users while giving administrators more control over shared infrastructure.

END WITH:::“With Storage Groups, users can focus on running their applications, while administrators remain responsible for where data is stored, who can use it and how much storage is available.”

