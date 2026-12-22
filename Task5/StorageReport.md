# Storage Groups

## 1. Purpose and scope

SysMon lets people run applications on shared hardware in a homelab or small business. A database on that host needs a place to keep its files when a container is replaced. If every user chooses a host directory independently, a deployment can expose another application’s files or consume the space it needs.

A **Storage Group** gives authorized users a named directory with a shared storage limit. An administrator sets the limit and grants access. The person deploying an application selects the group and specifies where the data should appear inside the container. SysMon resolves the host path and checks it against the group’s policy.

### A shared database for a student team

A university administrator creates **Student Projects** with a 50 GB quota and grants a student permission to use it. The student selects this group in Visual Builder and deploys PostgreSQL. A bind mount makes a host directory available inside the container. When the student replaces the container, reusing that mount preserves access to the database records.

Suppose the group now holds 48 GB and the next deployment requires another 5 GB. Only 2 GB remain. SysMon stops before generating Compose, preserves the existing files and alerts the administrator. The team can free space or request a higher limit. When the student retries, SysMon checks the latest policy and usage.

### User stories and priorities

The stories keep their original identifiers and priorities from Checkpoints 1 and 2. US2 defines the storage limit. US3 and US4 describe two ways to deploy an application within that limit.

| User story | Priority | User need |
| --- | --- | --- |
| **US2** · Storage quotas | Must have | As a Tier 1 administrator, I want to give a team 50 GB in an approved directory so its workloads cannot exhaust the host disk through that mount. |
| **US3** · Visual deployment | Should have | As a Tier 3 administrator, I want to select an image and assigned groups so SysMon generates a compliant Compose file for me. |
| **US4** · Compose import | Should have | As a Tier 1 administrator, I want to import an existing stack so I can reuse its configuration while applying the attached group’s limits. |

### Limits of the module

The quota covers the persistent data mapped into the group. Image layers, logs and other files outside that directory can still consume disk space. Compute Groups govern CPU, memory and GPU access. During deployment the backend applies both policies to the same configuration. Backup and directory migration fall outside the Storage Groups interface.

## 2. Functionality and use cases

An administrator must sign in before managing or using a group. Tier 1 and Tier 2 administrators can create, edit and delete groups when authorized. Tier 1 controls user access. Tier 3 can use assigned groups but cannot change their configuration. Figure SG-1 summarizes these roles.

{{{ Insert SG-1 here | Group use cases | Task1/use_case_diagrams/storage_groups.svg }}}

**US** stands for user story and **UC** for use case. Section 6 links these to the Storage Group acceptance checks for administration (**SG-A**) and deployment (**SG-D**).

**Listing groups.** Manage Groups shows the groups the caller can view, including usage and quota. Visual Builder offers only the groups the caller may use. A user with list access and no assignments sees an empty list. **SG-A10 and SG-D1.**

### UC5 · Create a group

In Manage Groups, the administrator selects **Create New Storage Group**, enters a unique name and a positive quota, then confirms. The backend checks free host space, provisions the directory and records the group. Invalid values, insufficient space or a duplicate name return the administrator to the form without creating a usable group. **SG-A1 to SG-A4.**

### UC7 · Change a name or quota

When the administrator confirms an edit, the backend rechecks usage and host capacity. Renaming preserves the directory and ID. If 30 GB are in use, a request to lower the limit to 20 GB fails and the old limit remains in effect. **SG-A5 and SG-A6.**

### UC6 · Delete an unused group

The administrator selects Delete Group and confirms the action. The backend checks for assigned users and bound volumes. Either blocks deletion, even if the group reports zero usage. For an empty, unreferenced group, the backend removes the quota record and directory. If the administrator cancels, the frontend sends no deletion request. **SG-A7 and SG-A8.**

### UC4 · Grant or revoke access

A Tier 1 administrator opens Manage Access, selects a user and group, and confirms the permission change. Authentication verifies the group with the backend. A valid grant or revocation affects subsequent requests, including a deployment from a form that was already open. An invalid or cancelled change preserves existing rights. **SG-A9, SG-A10 and SG-D3.**

### UC1 · Deploy through Visual Builder

A Tier 2 or 3 administrator enters the image tag, selects permitted Compute and Storage Groups, maps the data directory and chooses Docker or Podman. When the administrator selects Deploy, SysMon checks the configuration, generates Compose and starts the container. Access, path or quota failures stop generation. An unavailable engine leaves a draft for recovery. **SG-D1 to SG-D9.**

### UC1 · Import a Compose stack under US4

A Tier 1 administrator imports a Compose file. SysMon checks the mounts of each service. Invalid YAML or a path outside the attached group blocks the stack. SysMon reports the error location for invalid YAML and saves a draft if the engine is unavailable. **SG-D5, SG-D7 and SG-D10.**

## 3. Components and enforcement

Figure SG-2 shows the components involved in a deployment. The frontend collects the administrator’s choices. The backend checks the user’s rights with the Authentication System and controls the host directory. The backend handles a quota edit directly on the host. For a deployment, it also sends the approved configuration to the container engine.

{{{ Insert SG-2 here | System architecture | Presentation.pdf, slide 33 }}}

### Who owns each decision

**Frontend.** Manage Groups displays the group name, quota and measured usage. Visual Builder holds the selected group IDs and proposed mounts until submission. The frontend filters the available choices and reports errors. A group can change while a form is open, so the backend checks the submitted selection again.

**Authentication System.** This service manages identities, administrator tiers and permissions. It validates the caller’s token and supplies the user ID and tier. When a Tier 1 administrator changes a permission, Authentication asks the backend whether the referenced resource still exists before applying the change.

**Backend.** The backend manages group records, host directories and usage measurements. In the class model, `StorageService` validates configuration and quotas. `ComposeDeployment` uses the resulting host paths and compute limits to generate the configuration. Both the visual and imported workflows pass through these checks.

**Container engine.** Docker or Podman receives the checked configuration, creates the container and starts it. SysMon reports a successful deployment only after the engine confirms startup. If the engine times out, the backend keeps the configuration as a draft. A retry should first check whether the engine completed the previous request.

### How the backend checks a mount

For PostgreSQL 17, the user selects `postgres-data` under Student Projects. The backend resolves that relative name against the group directory and checks where the resulting path actually points. A path that escapes the directory through a parent reference or symbolic link fails validation. Checking the resolved path prevents a harmless-looking name from pointing outside the approved group.

### Why the host must enforce the quota

A deployment check can reject a known allocation that exceeds the remaining capacity. It cannot predict how much a database will grow after startup. All containers in a group draw on the same limit, so a second container must see the space already consumed by the first.

Consider two requests that each need 2 GB when the group has 3 GB left. Both fit in isolation, but approving both would exceed the limit. The backend must coordinate concurrent changes and check available capacity again before each allocation.

The host must also reject writes beyond the shared cap. Filesystem quotas and size-limited volumes are candidate mechanisms. Periodic measurements can show usage but cannot prevent a write between samples. The team still needs to choose the host mechanism.

## 4. Business objects and lifecycle

The **StorageGroup** object links a persistent directory to its quota. A deployment selects it by ID, so a change of name leaves existing mounts intact. Figure SG-3 shows how the configuration, validation service and deployment operation share the object.

{{{ Insert SG-3 here | Class diagram | Task4/StorageGroupsstuff.md, Slide 7 (Mermaid) }}}

### StorageGroup fields

The model’s `id` and `directory` map to `storageGroupId` and `hostPath` in the Checkpoint 3 API schema, `Task3/OpenAPI_yaml/components.yaml`.

| Field | JSON representation | Meaning and constraints |
| --- | --- | --- |
| `storageGroupId` | UUID string | Server-assigned ID used in URLs and deployment requests. |
| `name` | String | A nonempty name, unique at creation. |
| `hostPath` | String | The server assigns this directory on the managed host. Clients cannot edit it. |
| `quotaBytes` | Integer | Positive maximum for the whole group. A new limit cannot be lower than current usage. |
| `usedBytes` | Integer | Measured usage across all mounts. Always nonnegative and read-only. |
| `status` | String | Allowed values remain unspecified. |
| `createdAt` | Date string | Creation date in YYYY-MM-DD format. |

The difference between `quotaBytes` and `usedBytes` gives the group’s remaining allowance. Actual free space on the host may be lower. A quota increase must therefore pass a separate host capacity check.

### Users, permissions and container configurations

Multiple users and containers can share a group. A user has a tier and a set of permissions. Each permission pairs an action ID with a boolean grant. The group ID identifies the resource. The team still needs to specify how an action is linked to a particular group.

A `ContainerConfig` references the selected group through `storageGroupId`. A mount associates a location inside that group with a path in the container. In the example, the host directory `/srv/sysmon/student-projects/postgres-data` maps to `/var/lib/postgresql/data`. The data remains on the host when the container is replaced.

### Changes over the life of a group

Creation succeeds when the directory and quota record are both ready. If provisioning fails, the group must stay unavailable. A successful edit keeps its identity. A rejected edit leaves the previous configuration in force. Deletion requires the removal of user assignments and volume bindings.

A directory can still hold files after its last mount is removed. Until the team agrees on a retention policy, the proposed safeguard is to block deletion of nonempty directories.

## 5. Communication scenarios and API

### 5.1. Storage Group management

The frontend sends HTTP requests with `Authorization: Bearer <token>`. The backend calls `GET /v1/auth/validate`. On success, **200** returns `userId` (UUID) and `tier` (integer 1, 2 or 3). The backend checks access on every call. Missing, invalid or expired credentials return **401**. Insufficient rights return **403**.

{{{ Insert SG-4 here | Group management | Task3/sequence_diagrams/storage_group_management.svg }}}

Use `/v1/storage-groups` for the collection and `/v1/storage-groups/{storageGroupId}` for an item. UUIDs travel as strings. Section 4 defines the returned fields. All calls can return **401** or **403**.

| Method and target | Request body | Success | Other errors |
| --- | --- | --- | --- |
| **GET** collection | None | **200** Visible groups as an array, possibly `[]` | None |
| **POST** collection | `name` and `quotaBytes` | **201** Group and `Location` header with the item path | **409** Duplicate name<br>**422** Invalid input or insufficient host space |
| **PATCH** item | `name`, `quotaBytes` or both | **200** Updated group with the same ID and directory | **404** Missing group<br>**409** Limit below usage<br>**422** Input or capacity error |
| **DELETE** item | None | **204** No response body | **404** Missing group<br>**409** Group still in use |

#### Creating Student Projects

The frontend submits a 50 GB limit in bytes to `POST /v1/storage-groups`. An optional `Idempotency-Key` header prevents duplicate creation on retry.

```json
{"name": "Student Projects", "quotaBytes": 50000000000}
```

After provisioning, the backend returns **201 Created**. The `Location` header points to the new item. This example uses illustrative values for the UUID, path, status and date.

```json
{
  "storageGroupId": "7f1355c2-68be-47dc-9a4f-dc3da76fcb5f",
  "name": "Student Projects",
  "hostPath": "/srv/sysmon/student-projects",
  "quotaBytes": 50000000000,
  "usedBytes": 0,
  "status": "active",
  "createdAt": "2026-12-22"
}
```

#### Distinguishing an invalid limit from a conflict

A nonpositive quota is invalid (**422**). A 20 GB limit is valid in isolation but conflicts with 30 GB of existing data (**409**). Both failures preserve the previous quota and files.

Errors include `code` (int32) and `message` (string). A **422** response also supplies `field` (string). The application code below is illustrative.

```json
{"code": 422, "field": "quotaBytes", "message": "Quota must be positive"}
```

### 5.2. Access changes and container deployment

#### Changing a user’s rights

A Tier 1 administrator selects a user and group. The frontend sends `PATCH /v1/users/{userId}/permissions` to Authentication with `changes`, an array of objects. Each contains `id` (action UUID) and `isAllowed` (boolean). Authentication verifies the user and asks the backend to check the group. A missing user or group returns **404**. Invalid permission data returns **422**.

Success returns **200** with `userId` (UUID) and the updated `permissions` array. Revoking access blocks the next deployment even if the group is still visible in an open form.

#### Submitting a deployment

The frontend calls `GET /v1/compute-groups` and `GET /v1/storage-groups`. Each returns **200** with an array of groups. Visual Builder offers only permitted assignments. Clicking Deploy sends `POST /v1/containers` with image and engine strings, two group UUIDs and a volume array.

```json
{
  "image": "postgres:17",
  "engine": "docker",
  "computeGroupId": "013df70e-d31e-4bea-a34a-42e59068f1fd",
  "storageGroupId": "7f1355c2-68be-47dc-9a4f-dc3da76fcb5f",
  "volumes": [
    {"source": "postgres-data", "target": "/var/lib/postgresql/data"}
  ]
}
```

The proposed volume entry uses a relative `source` and absolute `target`, both strings. The team still needs to agree on the volume format and the exact strings for Docker and Podman. The 5 GB example in section 1 assumes a known requirement. The deployment message has no size estimate field.

{{{ Insert SG-5 here | Deployment | Task3/sequence_diagrams/container_deployment.svg }}}

#### Validation, engine responses and recovery

**Before generation.** The backend validates the token, deployment rights and both group references. Invalid credentials return **401**, insufficient rights **403**, a missing group **404**, an invalid image tag or path **422**, and a quota conflict **409**. In each case processing stops before the engine receives a request.

**On success.** The backend inserts compute limits and approved host paths into Compose. The engine returns **201** with `Id` (string) for `POST /containers/create`, then **204** for `POST /containers/{Id}/start`. SysMon responds with **201** and a `Location` header. The body includes `containerId` (UUID) and `status`, `image` and `engine` (strings).

**After startup.** The frontend opens `GET /v1/containers/{containerId}/telemetry`. The **200** response streams events as `text/event-stream`. Proposed types are a date-time string for `timestamp`, a number for `cpuPercent` and integers for `memoryBytes` and `diskBytes`.

**On timeout.** The backend saves Compose and returns **503** without reporting a successful start. The proposed error format places the draft UUID in `details`.

```json
{
  "code": 503, "message": "Container engine timed out",
  "details": {"draftId": "7baf2daf-2741-4cd7-8abc-610f6013c8b7"}
}
```

## 6. Acceptance criteria

Assume an authorized caller unless stated otherwise. Quotas use decimal GB.

### 6.1. Administration and access (SG-A) · US2

| ID | Given | When | Then |
| --- | --- | --- | --- |
| SG-A1 | Tier 1 or 2, unique name and enough space | Create a 50 GB group (UC5) | **201** with ID, path and quota. The new group appears in the list. |
| SG-A2 | Blank name or quota ≤ 0 | Submit creation (UC5) | **422** flags the field. No group is created. |
| SG-A3 | Too little host space | Confirm creation (UC5) | **422**. No group is provisioned. |
| SG-A4 | Name already in use | Reuse its name (UC5) | **409**. The original group stays intact. |
| SG-A5 | 30 GB used and enough host space | Raise the quota from 50 to 70 GB (UC7) | **200** with the new 70 GB quota, same ID and same directory. |
| SG-A6 | 30 GB used | Set a 20 GB limit (UC7) | **409**. The previous limit stays in force. |
| SG-A7 | User or volume attached | Confirm deletion (UC6) | **409**. The group and its data remain. |
| SG-A8 | An empty, unused group | Confirm deletion (UC6) | **204**. The group is no longer listed. |
| SG-A9 | Tier 1 and a valid group | Grant or revoke access (UC4) | The next request uses the new rights. Cancelling leaves the old rights in force. |
| SG-A10 | Invalid token or missing rights | List groups or attempt a change (UC4 to UC7) | **401** for an invalid token or **403** for denied access. No change takes effect. |

### 6.2. Deployment and persistence (SG-D) · UC1, US2 to US4

| ID | Given | When | Then |
| --- | --- | --- | --- |
| SG-D1 | Tier 3 administrator | Open Visual Builder | Only assigned groups are selectable. |
| SG-D2 | Valid image, groups and mount | Deploy within quota | **201** after startup. The approved paths and limits apply. Telemetry starts. |
| SG-D3 | Access revoked after selection (UC4) | Submit deployment | **403**. No Compose file is generated. |
| SG-D4 | Unknown group ID | Submit deployment | **404**. No container is created. |
| SG-D5 | Mount outside the group | Deploy visually or import Compose | **422** identifies the invalid path. The engine receives no request. |
| SG-D6 | 48 of 50 GB used | Request 5 GB more | **409**. SysMon stops generation, alerts the admin and preserves all files. |
| SG-D7 | Valid Compose, engine unreachable | Attempt deployment | **503** with the saved draft ID. No successful start is reported. |
| SG-D8 | A database with saved records | Recreate it with the same mount | The original records remain readable. |
| SG-D9 | Quota reached | Write via a bound mount | Writes over the shared limit fail. |
| SG-D10 | Tier 1 imports a stack with a group | Validate all services | Each mount respects the group. Invalid YAML or paths block the entire stack. |
