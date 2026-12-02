# Hermes Engineering Team — HET-001

Status: PROPOSED / implementation not started.
Baseline: feature/hermes-2-architecture @ 8a44ff0475833bf0372092bbef06418dd752148c.
Production migration remains NO-GO until the existing readiness and enforcement gates are satisfied.

## Goal

One coordinator and five ephemeral specialist roles (infrastructure, network, security,
deployment, verification/documentation) execute engineering workflows using project-scoped
structured state, not shared conversation history. Initial use case: dry-run planning for
a demonstration environment on Proxmox/Debian/Docker. No production side effects in HET-001.

## Reuse first

- Existing delegate_task and tools/delegate_tool_*: delegation, lifecycle and toolset selection.
- agent/delegation_context.py: child session identity and Kanban environment fencing.
- tools/delegation_output_schema.py: structured outputs. Its missing-jsonschema fallback is
  unacceptable for engineering contracts: require validation and fail closed at the engineering
  boundary without changing legacy delegation semantics.
- Existing Kanban dispatch, task/workspace/claim ownership and recovery: inventory before
  proposing a second scheduler or lock implementation.
- hermes_core domain/application/ports and ExecutionService.invoke_protected:
  preserve existing authorization and runtime ownership; never use legacy invoke as a bypass.
- Existing provider resolver, approvals, session persistence, prompt caching and regression gates.

Read AGENTS.md and applicable area instructions. Consult capability-approval-enforcement.md,
application-layer-foundation.md, migration-readiness-reassessment.md and actual current code.
The protected core contract is not evidence that every production mutation is protected.

## Roles

| Role | Responsibility | Authority in HET-001 |
| --- | --- | --- |
| orchestrator | validate plan, dependencies, budgets, status | synthetic planning only |
| infrastructure | VM/LXC, capacity, OS, storage | propose desired resources |
| network | addresses, routing, ports, DNS, VPN | propose network plan |
| security | independent policy review, approval requirements | advisory; cannot mint grants |
| deployment | services, compose, migrations, rollback plan | propose deployment |
| verification | independent evidence and documentation | simulated checks only |

Real mutation rights are explicitly out of scope. Role names and model responses are not
authorization. Future enforcement must bind validated principal, project, operation, resource,
final arguments, time, grant and approval at the actual effect owner.

## Contracts to evaluate

Task capsule: schema_version, project_id, run_id, task_id, attempt, role, objective,
dependency/artifact references with hashes, allowed capability references, deadline and
budget limits, output schema identifier. Immutable validated input; no raw secrets or shared
parent transcript. Scope and capabilities originate from trusted runtime, never the model.

Artifact envelope: schema_version, project_id, run_id, producer task/attempt, type, content
hash, validated payload, evidence references. Consumers reject mismatched project/run, stale
attempt and schema mismatch. Treat payload as untrusted data, not instructions.

Workflow DAG: validate unique nodes, existing dependencies and acyclicity. Only dependencies
with accepted results unblock children. Explicit terminal status and bounded retry/cancel
semantics. No PASS solely from an agent assertion.

Registry (future): resource ownership and observed/desired state, host/protocol-scoped port
reservations, network-scoped IP reservations, atomic reservations, reconciliation. Lease/fencing
tokens are required at mutation owner; TTL alone is not protection against stale writers.
Never blindly replay operations with unknown outcome.

## Delivery sequence

- HET-001.0: read-only audit and reuse matrix; baseline commit, actual tests and known gaps.
  Inventory existing Kanban, delegation, output schema, capability paths and extension/plugin
  mechanisms. Determine authoritative owners, suitable integration point, and smallest footprint.
- HET-001.1: versioned capsule and artifact contracts, six role descriptors, fail-closed validation,
  dry-run DAG on fake adapters. Keep it opt-in and out of normal prompt/tool schemas.
- HET-001.2: sandboxed delegation adapter with scoped input projection, validated artifacts,
  limits, cancellation, provider compatibility, and real-import tests in temporary HERMES_HOME.
- HET-002: durable registry and scheduling/recovery; reuse existing owners where feasible.
  Prove concurrent reservation, atomicity, idempotency, crash/restart, stale-owner rejection.
- HET-003: actual engineering adapters and approval gates; first staging workflow, independent
  verification and rollback evidence. Live changes require explicit operator authorization.
- HET-004: Web UI, monitoring, reusable workflows (website, VPN, demo, diagnosis).

## HET-001 acceptance gates

1. Existing behavior and public interfaces unchanged by default; no new unconditional core tool.
2. Two concurrent synthetic projects using overlapping artifact names cannot read/write each
   other's data; stale attempts and traversal/symlink escapes rejected at applicable boundaries.
3. Invalid/missing schema, missing validator, dependency cycle, missing dependency and invalid
   role fail closed; no unbounded retry.
4. Unknown capability, model-supplied grant, project mismatch and attempted mutation rejected;
   zero real SSH/Proxmox/Docker/DNS calls in dry-run.
5. Dependency failure blocks descendants, cancellation stops new dispatch, no fake PASS.
6. Existing delegation, provider, session, approval and Kanban regression tests pass. Use
   repository-supported test commands and a temporary HERMES_HOME; report exact commands,
   counts, failures and limitations. Do not equate mocks with live proof.
7. No changes to live config, credentials, running CT/VM, main/base branch; no merge or deploy.

## First implementation instruction

Start with HET-001.0 only. Record the audited HEAD, clean/dirty worktree, existing owner and
entry points, reuse decisions, evidence and recommended files for HET-001.1 in a dedicated
audit document. Do not invent new infrastructure when existing Kanban/delegation suffices.
Classify each item as VERIFIED, PARTIAL, UNVERIFIED or BLOCKED. If migration readiness is
NO-GO, maintain that decision; a new subsystem cannot bypass it. Stop at the audit checkpoint
and present exact tests and results for review before integrating runtime code.
