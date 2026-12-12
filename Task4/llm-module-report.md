# SysMon — LLM Module Report

**Module owner:** Hriday  
**Related modules:** Compute Groups (Kuba), Storage Groups (Igor), Containerization (Piotr)  
**Scope of this report:** motivation & purpose (a), usage examples (c), technical specification elements (d)

---

## a) Motivation and Purpose of the Application

### Introduction

Local AI is no longer a research hobby — it is becoming a default expectation for anyone who cares about cost, privacy, or control. Homelab users and small teams already own GPUs and spare RAM; what they lack is a **governed, product-like way** to turn that hardware into a usable LLM service without living in the terminal.

SysMon’s LLM module answers that gap. It lets any authenticated admin open an **LLM console**, paste a HuggingFace model, set a few runtime knobs (context length, CPU/GPU split, port), and spawn an **Ollama** server — but only if the estimated footprint fits their assigned **Compute Group**. First-time hosts get Ollama installed automatically. Running instances can be listed, stopped, and restarted from the same console.

The pitch in one line: **cloud-console convenience for private infrastructure — including local LLMs that cannot burn the box.**

### Why this feature exists

Without orchestration, “run a local model” usually means:

1. Install a runtime by hand.
2. Guess VRAM / RAM requirements.
3. Fight ports, drivers, and leftover processes.
4. Hope a junior teammate does not start a 70B model on a shared box.

Enterprise panels (Azure AI Studio, AWS Bedrock consoles) hide that pain — but they also pull data and billing into someone else’s cloud. Homelab tools (Portainer, Cockpit, raw Compose) manage containers well, yet treat “spawn me Llama” as an afterthought. SysMon sits in the middle: **private metal, public-cloud UX, resource law enforced before anything starts.**

### Comparison with existing tools

| Tool / approach | What it does well | Where SysMon’s LLM angle wins |
| --- | --- | --- |
| **Ollama CLI / desktop** | Excellent local runtime | No multi-user tiers, no Compute Group gates, no shared admin console |
| **Open WebUI / similar UIs** | Chat front-ends on top of Ollama | Chat ≠ orchestration; usually no host-level quota / cgroup governance |
| **Portainer / Yacht** | Container lifecycle UX | Model spawn, HF paste-and-go, and CG validation are not first-class |
| **Azure / AWS LLM consoles** | Polished “deploy a model” UX | Cloud lock-in, cost, and data residency — opposite of SysMon’s audience |
| **Raw Compose + scripts** | Maximum flexibility | High skill floor; easy for one user to starve the host |

SysMon does not replace Ollama. It **productizes** it: install once, validate against shared compute policy, expose a stable endpoint, manage the instance lifecycle through the same auth model as containers and groups.

### Inter-aspect commentary (how LLM fits the four modules)

The LLM module is not a side quest; it is the clearest proof that SysMon’s governance story is real.

- **Compute Groups (Kuba)** — Hard dependency. Before spawn, SysMon estimates model needs and compares them to the caller’s assigned group (CPU / RAM / GPU). Oversized models fail closed with a clear error instead of silently OOMing the host. This is the same policy language used when deploying containers.
- **Containerization (Piotr)** — Same product philosophy: users should not SSH in to “make something run.” Containers get a visual / Compose path; LLMs get a console path. Both end in a managed runtime on the host with telemetry-friendly lifecycle.
- **Storage Groups (Igor)** — Models and caches consume disk. Even where spawn is compute-gated first, the long-term story is the same as containers: bounded host resources, not an unbounded free-for-all. Shared vocabulary (groups, quotas, “does this fit?”) keeps the UX coherent.
- **Auth & tiers** — Tier 1–3 admins can all reach the console (US5), so newer admins can run models without host root rituals — while still being constrained by whatever Compute Group Tier 1 assigned them.

Together: containers ship apps; **LLMs ship intelligence** — under the same roof and the same rules.

### Conclusions (section a)

1. **Purpose:** Give homelab and SMB operators a private, Azure-like path to run local LLMs without abandoning resource safety.
2. **Differentiation:** Combine Ollama’s local inference with SysMon’s Compute Group enforcement and multi-tier admin model — something neither pure LLM UIs nor pure container panels deliver cleanly.
3. **Strategic role:** The LLM module is the “wow” feature that makes governance *visible*: the system refuses bad spawns instead of apologizing after an outage.
4. **Fit for pitch:** Investors and users both understand the ask — local AI is hot; shared hardware without guardrails is a liability. SysMon sells the guardrails with the thrill.

---

## c) Usage Examples (User Story Extensions)

Base story (**US5**): *As an authenticated admin (any tier), I want to spawn an Ollama LLM server from a HuggingFace model under my assigned Compute Group limits, so that I can run local inference without manually installing or tuning the runtime on the host.*

The extensions below show the same feature serving **non-experts, small businesses, and technical power users** — supporting the claim that SysMon is usable by “anyone” on the team, not only the person who installed Docker.

### Example 1 — Small business: private assistant on company hardware

**Persona:** Marta, Tier 3 admin at a 12-person agency. She is comfortable with web UIs, not with `systemd` or CUDA flags.

**Story:** Marta opens the LLM console, pastes a small instruction-tuned HuggingFace repo recommended by her Tier 1 admin, leaves defaults for context length, picks the port shown as free, and clicks **Spawn**. SysMon installs Ollama if needed, checks her “Basic” Compute Group (2 cores / 4 GB), starts the server, and shows an endpoint she can point their internal chatbot at.

**Why it matters:** No vendor API keys, no data leaving the office LAN, no SSH session. Failure mode she can understand: “model too large for your Compute Group” — she asks Tier 1 for a bigger group instead of guessing VRAM.

### Example 2 — Homelab family / shared NAS box

**Persona:** Alex (Tier 1) and two flatmates (Tier 3) sharing one GPU machine.

**Story:** Alex creates Compute Groups (“Light”, “GPU Full”). Flatmates spawn 7B-class models on Light; Alex alone can spawn heavier models on GPU Full. When someone picks a model that does not fit, spawn is refused. Alex can stop runaway instances from the console without killing random PIDs.

**Why it matters:** Shared enthusiasm for local AI without one roommate taking down Plex, Home Assistant, and the LLM at once.

### Example 3 — Student / new admin learning by doing

**Persona:** Kasia, Tier 3, first week on the team.

**Story:** She tries a large model; SysMon blocks it against her group. She retries with a smaller repo, succeeds, then uses **Stop** / **Restart** from the instance list after changing context length with a teammate’s help.

**Why it matters:** The product teaches resource awareness in the UI. “Anyone can use it” includes people who learn *by* using it — without giving them root.

### Example 4 — Power user migration (technical, still inside the product)

**Persona:** Omar, Tier 1, already runs Ollama on another machine.

**Story:** He pastes the same HuggingFace refs he used elsewhere, sets `-ngl`-style GPU split and a fixed port for reverse-proxying, and spawns under an unrestricted (or high-limit) Compute Group. He manages multiple instances from the console during A/B testing of models.

**Why it matters:** Experts are not forced into a toy path; they get speed and repeatability while juniors stay sandboxed.

### Example 5 — Abnormal paths as real usage (not just diagrams)

| Situation | What the user sees / gets | Product claim reinforced |
| --- | --- | --- |
| Ollama missing on host | Automatic install attempt; clear error if install fails | Zero-setup promise with honest failure |
| Model exceeds Compute Group | Spawn refused with resource detail | Governance before damage |
| Port already in use | Asked to pick another port | Safe multi-instance coexistence |
| Pull or start fails | Instance marked failed; notification | Operable lifecycle, not silent hang |
| Stop cancelled | Running instance unchanged | No accidental downtime |

### Acceptance-shaped checklist (from US5, for demos)

1. Open LLM console → Ollama ensured.  
2. Paste HF repo + set context / CPU–GPU split / port → Spawn.  
3. Validation against assigned Compute Group.  
4. Success → listening endpoint listed in console.  
5. Later → stop or restart from the same place.

---

## d) Elements of the Technical Specification

This section keeps diagrams **presentation-simple**. Full formal diagrams live in Task1–Task3; below are the versions you can put on slides without losing the story.

### d.1 Context — where the LLM module sits

```text
                    ┌─────────────────────────┐
                    │     SysMon Frontend     │
                    │      (LLM Console)      │
                    └───────────┬─────────────┘
                                │ REST /v1/llms
                                ▼
┌──────────────┐    ┌─────────────────────────┐    ┌────────────────┐
│ Auth System  │◄──►│     SysMon Backend      │───►│ Ollama Runtime │
│ tier, token  │    │ ensure · validate ·     │    │ pull · serve   │
└──────────────┘    │ register instances      │    └────────────────┘
                    └───────────┬─────────────┘
                                │ uses limits from
                                ▼
                    ┌─────────────────────────┐
                    │     Compute Group       │
                    │   CPU / RAM / GPU caps  │
                    └─────────────────────────┘
```

**Slide takeaway:** Frontend never talks to Ollama directly; Backend owns install, policy, and lifecycle.

### d.2 Spawn flow (simplified activity)

```text
[Open console] → [Configure model + params] → [Click Spawn]
        → Ensure Ollama (install if missing)
        → Estimate model needs
        → Fit Compute Group? ──No──► Error (stop)
                │ Yes
                ▼
        Port free? ──No──► Error (stop)
                │ Yes
                ▼
        Pull model → Start server → Register instance → Show endpoint
```

Abnormal exits (install fail, CG exceed, port busy, start fail) all **stop without** leaving a “successful” listening service.

### d.3 Instance lifecycle (simplified state machine)

```text
[*] → RuntimeCheck → Configuring → Validating → Starting → Running
         │                              │            │
         └→ Installing ─────────────────┘            └→ Failed
                              │
                         (CG / port fail)
                              └→ Failed

Running → Stopping → Stopped
Running → Running   (restart = stop then start)
Stopping → Running  (cancel stop)
```

**Slide takeaway:** `Running` is the only happy steady state; governance failures share the same `Failed` sink as install/start failures — easy to narrate in a pitch.

### d.4 API surface (message shape, talk track)

| Operation | Contract (sketch) | Outcome |
| --- | --- | --- |
| Spawn | `POST /v1/llms` + Bearer token + `{modelRepo, contextLength, cpuGpuSplit, port, computeGroupId}` | `201` + `{llmId, endpoint, status, ...}` |
| List | `GET /v1/llms` | JSON array of instances |
| Stop | `POST /v1/llms/{llmId}/stop` | status update |
| Restart | `POST /v1/llms/{llmId}/restart` | status update |

**Key abnormal codes (pitch-friendly):** `403` no permission / group; `409` CG or port conflict; `503` install failure; `502` pull/start/stop failure against Ollama.

Auth on every call: `Authorization: Bearer <token>` → `{userId, tier}`.

### d.5 Component responsibilities (one slide)

| Component | LLM responsibility |
| --- | --- |
| **Frontend** | LLM console UI; spawn form; instance list; stop/restart confirmations |
| **Backend** | Ensure/install Ollama; estimate & validate vs Compute Group; pull/start; register; stop/restart |
| **Auth** | Token validation; tier; whether caller may use the chosen `computeGroupId` |
| **Ollama** | Actual model pull and HTTP inference server |
| **Compute Group** | Policy object consumed at validation time (not a separate LLM subsystem) |

### d.6 Diagram index (existing full versions)

Use these in an appendix or “deep dive” backup slides:

| Artifact | Path |
| --- | --- |
| Use case — Spawn LLM | `Task1/use_case_diagrams/spawn_llm.svg` |
| Use case — Ensure Ollama | `Task1/use_case_diagrams/ensure_ollama.svg` |
| Use case — Manage instances | `Task1/use_case_diagrams/manage_llm_instances.svg` |
| Activity — Spawn | `Task2/activity_diagrams/spawn_llm.svg` |
| State — Instance lifecycle | `Task2/state_diagrams/llm_server_lifecycle.svg` |
| Sequence — Spawn | `Task3/sequence_diagrams/spawn_llm.svg` |
| Sequence — Manage instances | `Task3/sequence_diagrams/manage_llm_instances.svg` |

---

## Pitch bridge (for the combined presentation)

When you stitch modules together for the Shark Tank-style deck:

1. **Hook:** Everyone wants local AI; nobody wants a roommate (or intern) to melt the GPU host.  
2. **Product:** SysMon — private infra with a cloud-console feel.  
3. **Your beat (LLM):** Paste a model → we install the runtime → we enforce Compute Groups → you get an endpoint.  
4. **Proof:** US5 + the five usage personas above + one simplified sequence (Frontend → Backend → Auth → Ollama).  
5. **Close with teammates:** Containers ship the apps (Piotr); Compute & Storage Groups are the law (Kuba, Igor); LLMs are the killer demo that the law actually works.

---

*End of LLM module report (sections a, c, d).*
