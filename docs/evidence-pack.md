# Evidence pack specification

Status: **draft**. Sections 2 (audit log) and 4 (agent register) are written; the other sections are placeholders.

Article references follow Regulation (EU) 2024/1689 as amended by the Digital Omnibus (Regulation (EU) 2026/1744). None have been checked against the consolidated text yet, so every reference is marked `[unverified]` until it is.

## What an evidence pack is

An evidence pack is a bundle that Ledger exports for one or more agents over a fixed time window. A provider or deployer hands it to an auditor, a notified body or a market surveillance authority.

The pack provides evidence and documentation support. It records what happened and how that record can be checked. It never states that a system is compliant.

Each section below answers three questions:

- **Contains**: what is in the section.
- **Answers**: which AI Act article it supports.
- **Rejected if**: what an auditor would not accept.

## Sections

1. Manifest and integrity (placeholder)
2. Audit log (drafted)
3. Human oversight records (placeholder)
4. Agent register and risk classification (drafted)
5. Technical documentation support (placeholder)

---

## 1. Manifest and integrity

_Not drafted._

- **Contains (sketch):** pack ID, creation time, Ledger version, exporter role (provider or deployer), agents and time window covered, list of files with their hashes, signature over the manifest, the OTel GenAI semantic conventions version used at ingest.
- **Answers:** no article of its own. It makes every other section verifiable.
- **Rejected if:** TBD.

---

## 2. Audit log

A record of what each agent did during the pack window, in an order that can be checked: model calls, tool calls, agent hand-offs, errors and human interventions.

### 2.1 Answers

| Article | What it asks | What the section supplies |
|---|---|---|
| Art. 12(1) `[unverified]` | High-risk systems technically allow automatic recording of events over their lifetime. | The recorded events. The capability itself belongs to the agent: it must be instrumented with OTel, and Ledger is where the records land. Ledger alone does not give an agent this capability. |
| Art. 12(2)(a)–(c) `[unverified]` | Logging enables identifying risk situations or substantial modification, post-market monitoring (Art. 72), and deployer monitoring (Art. 26(5)). | Event types and fields chosen so each purpose can be traced back to records (see 2.2). |
| Art. 19(1) `[unverified]` | Providers keep automatically generated logs under their control for an appropriate period, at least six months unless other Union or national law says otherwise. | Retention statement (2.6). |
| Art. 26(6) `[unverified]` | The same retention duty for deployers. | Retention statement (2.6). |
| Art. 21(2) `[unverified]` | On reasoned request, providers give the competent authority access to the logs. | The pack is the format for handing them over. |

**Agents that are not high-risk.** None of the articles above require this log for an agent the register does not classify as high-risk. The pack still includes the log, but labels it as voluntary evidence and does not cite Art. 12 as an obligation for that agent.

### 2.2 Contains: scope statement

- Agents covered, by register ID, and every agent version active in the window.
- Time window in UTC, and the environment (e.g. production).
- The exporter's role (provider, deployer or both), which decides which retention article applies.

### 2.3 Contains: records

One record per ingested event. Fields:

| Field | Source | Notes |
|---|---|---|
| `seq` | Ledger | Increases by one per record in the chain. No gaps. |
| `recorded_at` | Ledger ingest clock | UTC. |
| `event_start`, `event_end` | OTel span timestamps | UTC. |
| `agent_id`, `agent_version` | `gen_ai.agent.id`, mapped to the register | Must resolve to a register entry (section 4). |
| `trace_id`, `span_id`, `parent_span_id` | OTel | Lets the auditor rebuild the call tree. |
| `event_type` | `gen_ai.operation.name` (e.g. `chat`, `invoke_agent`, `execute_tool`), plus Ledger-native types | Ledger-native types: `human_intervention`, `ingest_gap`, `config_change`. |
| `actor` | Agent ID, or the identified person for human events | Links to section 3. |
| `model` | `gen_ai.request.model`, `gen_ai.response.model` | Both, when they differ. |
| `tool` | `gen_ai.tool.name` | For tool calls. |
| `outcome` | Span status, `error.type` | |
| `content_ref` | Ledger | Hash of the input/output content, plus a pointer to the content store if content was captured. See open question on personal data. |
| `prev_hash`, `record_hash` | Ledger | The hash chain. |

The OTel GenAI semantic conventions are still in development status, and attribute names can change between versions. The manifest records which version was used at ingest.

### 2.4 Contains: chain verification material

- Hash algorithm and the canonical serialisation used to hash a record.
- First and last `seq` and hash in the window, plus the hash of the record just before the window. This lets an auditor verify an exported slice without the full chain.
- Signed checkpoints of the chain head taken during the window, with the signing key ID.
- A verification procedure the auditor can run offline, without a running Ledger instance.

### 2.5 Contains: coverage statement

- **Sampling.** The sampler configuration at the ingest boundary. Agent spans must be recorded at 100%. Any period with lower sampling is listed.
- **Content capture.** Whether prompt and response content was captured, per agent and period. GenAI instrumentors do not capture message content by default.
- **Known gaps.** Every ingest outage or detected loss (e.g. spans whose parent never arrived, collector drop counts), with time range and cause. Each gap is also an `ingest_gap` record in the chain.
- **Clock.** The clock source, and the largest observed difference between event time and `recorded_at`.

### 2.6 Contains: retention statement

- Retention period configured per agent.
- Earliest record still held.
- Whether any part of the window falls outside what is still held.

### 2.7 Rejected if

1. `seq` has gaps, or the chain breaks, and the coverage statement does not explain it.
2. The chain can only be verified with Ledger itself. The auditor needs a documented offline procedure.
3. The chain has no external anchor. Anyone who controls the database can recompute a hash chain from start to end. Without signed checkpoints whose key or head hashes live outside that database, the log is not meaningfully tamper-evident.
4. Sampled telemetry is presented as a complete record.
5. Records don't resolve to a registered agent and version.
6. Only model calls are logged. Agents act through tools; without tool calls the auditor can see what the agent said but not what it did.
7. Timestamps lack a timezone or a stated clock source, or event times come after ingest times with no explanation.
8. A high-risk agent's logs are kept for less than six months, or no retention period is stated `[unverified]`.
9. Art. 12 is cited for an agent the register does not classify as high-risk (overclaiming), or a high-risk agent has no log at all.
10. Human interventions in section 3 have no matching `human_intervention` records here, or the other way round.

### 2.8 Open questions

- **Personal data vs. an append-only log.** Prompts and outputs often contain personal data. GDPR storage limits and erasure requests conflict with a log that never deletes. One option: the chain holds only content hashes, and content sits in a separate store that can expire or be crypto-shredded without breaking the chain. This needs deciding before the record schema is final.
- **Anchoring without outbound calls.** Where the signing key lives (file, HSM) and where checkpoint heads go so they sit outside the operator's database. RFC 3161 timestamping needs an outbound call, so it can only be opt-in.
- **Content capture policy.** Required, recommended or optional, and does that depend on risk class?
- **Chain order.** Proposal: chain order is ingest order, not event order. OTel exports a span when it ends, so a parent `invoke_agent` span arrives after its children. Event order can be rebuilt from timestamps and span IDs.
- **Granularity.** One record per span, or also one per span event / GenAI log event?
- **Hashing.** Proposal: SHA-256 over JSON canonicalised with RFC 8785 (JCS), to reuse a standard instead of inventing a serialisation.
- **Remote biometric identification.** Art. 12(3) `[unverified]` adds minimum logging fields for these systems. Support them, or exclude them from v1 and say so in the pack?

---

## 3. Human oversight records

_Not drafted._

- **Contains (sketch):** who is assigned oversight for each agent, with their competence, training and authority. Each intervention (approve, reject, override, stop): who did it, when, and which audit log records it links to.
- **Answers:** Art. 14 `[unverified]` (system designed for oversight, including override and stop). Art. 26(2) `[unverified]` (deployer assigns oversight to competent people).
- **Rejected if:** TBD.

---

## 4. Agent register and risk classification

The agents the organisation running Ledger has registered, what each one is for, and how a named person classified it under the AI Act. The other sections depend on it: audit log records resolve to a register entry (section 2), oversight assignments attach to one (section 3), and the risk class decides which articles the pack cites for each agent.

**Ledger does not classify agents.** It records the classification a person made, their reasoning, and whether the agent's recorded behaviour still matches what was classified. The pack never states that a classification is correct.

### 4.1 Answers

| Article | What it asks | What the section supplies |
|---|---|---|
| Art. 5 `[unverified]` | Certain AI practices are prohibited. | A screening record for each prohibited practice (4.3). |
| Art. 6(1) and Annex I `[unverified]` | A system is high-risk if it is a safety component of a product covered by Annex I legislation, or is such a product itself, and that product needs third-party conformity assessment. | The high-risk basis, naming the Annex I legislation (4.3). |
| Art. 6(2) and Annex III `[unverified]` | Systems used in the Annex III use cases are high-risk. | The high-risk basis, naming the Annex III point (4.3). |
| Art. 6(3)–(4) `[unverified]` | An Annex III system is not high-risk if it meets one of the conditions in 6(3) and does not profile natural persons. The provider documents this assessment before the system is placed on the market or put into service, and hands it over on request. | The Art. 6(3) assessment record (4.3). |
| Art. 3(3), 3(4) and 25 `[unverified]` | Who is the provider and who is the deployer, and when a deployer or other party becomes the provider. | The role for each agent (4.2). |
| Art. 49 and 71 `[unverified]` | Registration in the EU database. Check whether the Omnibus changed this duty for Art. 6(3) cases. | The registration reference, or why none is needed (4.3). |
| Art. 50 `[unverified]` | Transparency obligations for some systems, whatever their risk class. | The transparency record (4.3). |
| Art. 27 `[unverified]` | Some deployers carry out a fundamental rights impact assessment before using an Annex III high-risk system. | Whether one is required, and a reference to it. Ledger does not hold the assessment. |
| Art. 3(23) and 12(2)(a) `[unverified]` | Logging helps identify substantial modifications. | Version history (4.2) and the comparison of declared and observed behaviour (4.4). |

### 4.2 Contains: agent entries

One entry per agent in the pack, as it stood at the start of the window. Changes during the window are in 4.5.

| Field | Notes |
|---|---|
| `agent_id` | Register ID. Stable across versions. Audit log records resolve to it. |
| `name`, `description` | |
| `owner` | The person or team accountable for the agent. |
| `role` | Provider, deployer or both, for this agent. If the organisation is only the deployer: the provider's name and a reference to the instructions for use it supplied. |
| `intended_purpose` | What the agent is for, including the context and conditions of use (Art. 3(12) `[unverified]`). The classification is made against this. |
| `deployment_context` | Who uses the agent, who is affected by its outputs (staff, customers, the public), and in which Member States. |
| `runtime_ids` | The telemetry values that map to this entry, e.g. `gen_ai.agent.id`, `gen_ai.agent.name`, `service.name`. |
| `status` | Active or retired, with dates. |

Each agent has one or more versions:

| Field | Notes |
|---|---|
| `version` | Matches `agent_version` in the audit log. |
| `active_from`, `active_to` | UTC. |
| `models` | Declared models: provider and model ID. For a general-purpose AI model, a reference to the documentation its provider supplies to downstream providers (Art. 53(1)(b) `[unverified]`). |
| `tools` | Declared tools: name, what it does, which systems it reaches, and whether it only reads or can act (send, write, pay, delete). |
| `change_summary` | What changed from the previous version. For a high-risk agent, whether the change was assessed as a substantial modification (Art. 3(23) `[unverified]`). |
| `classification_id` | The classification in force for this version. |

### 4.3 Contains: classification records

One record per classification decision. A new decision supersedes the old one and never overwrites it.

| Field | Notes |
|---|---|
| `classification_id`, `supersedes` | |
| `agent_id`, `versions` | The versions the decision covers. |
| `scope` | In scope of the Act, or excluded with the reason: an Art. 2 exclusion, or not an AI system under Art. 3(1) `[unverified]`. |
| `art5_screening` | For each practice in Art. 5(1)(a)–(h) `[unverified]`: whether it applies, with a reason. |
| `risk_class` | `high_risk`, `annex_iii_not_high_risk`, `not_high_risk` or `out_of_scope`. |
| `high_risk_basis` | For `high_risk`: Art. 6(1) and the Annex I legislation, or Art. 6(2) and the Annex III point (e.g. Annex III 4(a)). |
| `art6_3_assessment` | For `annex_iii_not_high_risk`: the Annex III point, which Art. 6(3) condition applies and why, a statement that the agent does not profile natural persons, and the date the assessment was made. |
| `transparency` | Which Art. 50 paragraphs apply (e.g. 50(1) for agents that interact directly with people, 50(2) for agents that generate synthetic content) and how each is met. Recorded for every class, not only high-risk. |
| `deployer_duties` | For a high-risk agent the organisation deploys: whether a fundamental rights impact assessment is required (Art. 27) and where it is, and whether the organisation must register as deployer (Art. 26(8) and 49(3)) `[unverified]`. |
| `eu_database` | EU database registration ID (Art. 49 and 71 `[unverified]`), or the reason none is needed. |
| `guidance` | Commission guidelines (Art. 6(5) `[unverified]`), standards or legal advice the decision relied on. |
| `rationale` | The reasoning from the intended purpose to the class, in plain text. |
| `classified_by`, `classified_at` | A named person and their role. |
| `reviewed_by`, `reviewed_at` | An optional second person. See open questions. |

### 4.4 Contains: declared vs. observed

For each agent version active in the window, a comparison of the register against the audit log (section 2):

- Models seen in `gen_ai.request.model` or `gen_ai.response.model` that the version does not declare.
- Tools seen in `gen_ai.tool.name` that the version does not declare.
- Declared tools never seen in the window (for information only).
- Records for a version outside its `active_from`–`active_to` range.
- **Unregistered agents.** Activity whose runtime IDs map to no register entry, with first seen, last seen and record count. Ledger records this activity and never drops it.

This is what turns the register from a declaration into evidence: the auditor can check that the agent that was classified is the agent that ran.

### 4.5 Contains: register history

- The register as it stood at the start of the window.
- Every change during the window (new agents, new versions, new classifications, retirements), each with who made it and when.
- Each change is also a record in the audit log chain (section 2), so the history is tamper-evident in the same way as agent activity.

### 4.6 Rejected if

1. The intended purpose is too vague to classify against (e.g. "internal assistant"). The auditor cannot check the class against Annex III.
2. The classification follows the model, not the use. For example: "built on a general-purpose model, so not high-risk". The class depends on what the agent is used for.
3. An Annex III agent is treated as not high-risk without an Art. 6(3) assessment dated before it was put into service, or the agent profiles natural persons `[unverified]`.
4. A classification has no named person or date, or was produced by a tool with no person owning it.
5. A classification covers an older version: the model, tools or intended purpose changed afterwards and no review is recorded.
6. The audit log shows models or tools that the register does not declare for that version, with no explanation.
7. Activity from unregistered agents in the window is missing from the pack.
8. The pack shows only the current classification, not the one in force during the window.
9. No role is stated for an agent, or the stated role is wrong. Two common cases:
   - An organisation that built an agent and runs it in-house lists itself only as deployer. Putting a system into service under its own name, including for own use, makes it the provider (Art. 3(3) and 3(11) `[unverified]`).
   - A deployer turned a third-party agent to a high-risk use and still claims to be only the deployer (Art. 25(1)(c) `[unverified]`).
10. Art. 50 duties are left out because the agent is not high-risk.
11. There is no record that Art. 5 was considered, or only a bare "not prohibited".

### 4.7 Open questions

- **Omnibus changes.** Did Regulation (EU) 2026/1744 remove the Art. 49(2) registration duty for Art. 6(3) cases, and how did it move the dates from which high-risk obligations apply? Both change the classification record.
- **Obligations in force.** Obligations apply from staggered dates (Art. 113 `[unverified]`), and the Omnibus moved some of them. Should the classification record list which obligations applied to the agent during the window, so the auditor does not have to work it out?
- **Multi-agent systems.** The Act classifies AI systems, not agents. When a supervisor agent hands work to a sub-agent that screens CVs, is the high-risk system the sub-agent or the whole system? One option: a `system` grouping that carries the classification, with its agents inheriting it.
- **Mapping telemetry to entries.** `gen_ai.agent.id` is often generated by the framework at runtime, or missing. Options: require instrumentation to set it to the register ID; map on `service.name` plus `gen_ai.agent.name`; take the version from `service.version`.
- **Model matching.** Request and response models often differ, e.g. an alias that resolves to a dated snapshot. Declare exact model IDs, or model families with patterns?
- **Guided classification.** Should Ledger walk the person through Art. 5, Annex III and the Art. 6(3) conditions? That would make records more complete, but Ledger must never output a class on its own.
- **Second-person review.** Required for `high_risk` and `annex_iii_not_high_risk` decisions, or optional?
- **Event type for register changes.** Reuse `config_change`, or add `register_change` to the Ledger-native types in 2.3?
- **Open-core boundary.** Section 2 cannot work without the register, so the basic register belongs in core. Which parts, if any, are enterprise (e.g. approval workflows)?

---

## 5. Technical documentation support

_Not drafted._

- **Contains (sketch):** the parts of Annex IV that Ledger can evidence from data it holds, such as the logging setup, oversight measures and monitoring. Not the full Annex IV.
- **Answers:** Art. 11 and Annex IV `[unverified]`.
- **Open:** whether this section belongs in v1 at all.
