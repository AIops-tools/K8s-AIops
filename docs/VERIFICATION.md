# Live verification status

This document records what has and has not been validated against a real
Kubernetes cluster, so the maturity claim is auditable rather than a vibe.

## Already live-verified ✅

`k8s-aiops` was exercised end-to-end against a **real kind cluster (v1.36)** on
2026-07-16. What was checked:

- Connectivity via `k8s-aiops doctor` against a live API server.
- Three classes of pod-failure root-cause analysis against deliberately broken
  workloads.
- A governed write with a real inverse: scaling a Deployment recorded
  `previous_replicas` and the recorded undo restored the prior replica count.
- CLI writes routing through the governed path (audit rows actually landed).

## Not yet live-verified ⚠️

- ~~The **diagnostics/RCA tools added in this release** (`pod_health_rca`,
  `workload_readiness_rca`) are unit-tested against synthetic pod/workload rows
  but have not been re-run against a live cluster.~~ **Both closed 2026-08-10
  against a real kind cluster (Kubernetes v1.34.0)** carrying deliberately
  seeded faults — a CrashLoopBackOff deployment scaled to 2, an
  ImagePullBackOff, a Pending pod requesting 64 CPU / 200Gi, and a healthy
  control.
  - `pod_health_rca` classified all four correctly over 6 pods, worst-first
    with explicit ranks, and did **not** flag the healthy pod: image-pull
    failure and CrashLoopBackOff as `critical` (with real restart counts),
    unschedulable as `warning`.
  - `workload_readiness_rca` flagged `badimage` 0/1 and `crasher` 0/2 as
    under-replicated and left the two 1/1 deployments alone. Its **rollout-stuck
    branch** was then exercised for real by shrinking `progressDeadlineSeconds`
    until the stuck ReplicaSet produced a genuine
    `Progressing=False (ProgressDeadlineExceeded)` — reported as `critical`.
  - **A real defect surfaced**: the unschedulable finding reported only the
    condition's *reason* ("Unschedulable") and dropped its *message* — the part
    that actually answers the question ("0/1 nodes are available: 1 Insufficient
    cpu, 1 Insufficient memory"). The finding told the operator to go run
    `kubectl describe` for a fact the tool already held, which an agent with no
    shell cannot do at all. The scheduler's message is now carried in both
    `detail` and `cause`, with the bare category kept as the fallback when the
    server supplies no message.
- Managed control planes (EKS / GKE / AKS) — only kind and k3s-shaped clusters
  have been touched. Cloud-specific API differences are unexercised.

## What the mock suite guarantees

Every module imports; the CLI builds; every MCP tool carries the
`@governed_tool` harness marker; write tools record the correct inverse undo
descriptor against a mocked client; RCA heuristics are unit-tested against
synthetic telemetry. It does **not** prove field shapes match every real API
server version.

## Checklist to (re)verify against a live cluster

Use a throwaway namespace. Never verify against production workloads.

```bash
uv tool install k8s-aiops
k8s-aiops doctor
```

### 1. Connectivity
- [ ] `k8s-aiops doctor` → green against the target kubeconfig context.

### 2. Reads return real, well-shaped data
- [ ] Workload/pod listing matches `kubectl get` for the same namespace.
- [ ] `k8s-aiops diagnose pod-health` → deliberately break a pod
      (bad image → `ImagePullBackOff`; a crashing command → `CrashLoopBackOff`;
      a tiny memory limit → `OOMKilled`) and confirm each is flagged with the
      correct reason and restart count.
- [ ] `k8s-aiops diagnose workload-readiness` → scale a Deployment beyond
      schedulable capacity and confirm ready<desired is reported.

### 3. A reversible write + its undo
- [ ] Scale a Deployment; confirm the result carries an `_undo_id` and an audit
      row lands in the audit DB.
- [ ] `k8s-aiops undo apply <id>` → the **prior** replica count is restored
      (proves undo captured pre-state rather than guessing).

### 4. Governance records (it does not gate)
- [ ] A `high`-risk op (e.g. `delete_deployment`) with no approver set runs to
      completion — the skill authorizes nothing — and lands an audit row tagged
      `risk_tier=review`. There is no read-only switch, policy file, or approval
      gate to test.
- [ ] A tight poll loop trips the runaway budget guard (a safety backstop, not
      authorization).

### 5. Cleanup
- [ ] Delete the test namespace; confirm the delete is audited.

## Criteria to claim full live verification

Every box above ticked against a recorded Kubernetes version, any field-shape
mismatch fixed and covered by a test, and the result written up with the date
and version. Until the RCA tools are re-run live, this document must keep the
"not yet live-verified" section accurate.

## Governance hardening — local synthetic verification (2026-10-30)

The shared governance tests exercise a durable `pending` row before a write, refusal when the audit DB cannot persist that row, a visible pending row after finalization failure, explicit reconciliation to `unknown`, async/preview parity, result minimization, and metadata-only telemetry with `AIOPS_WORKFLOW_ID`. The tests use a temporary SQLite DB and synthetic tools; they do not claim a new live upstream write was performed. Existing audit rows and rotated archives from earlier releases are not automatically scrubbed. A pending intent from another process is never auto-reconciled. On POSIX the rotation/intent lock spans processes; on Windows it currently protects only threads in this process.


## MCP execution outcome consistency — 2026-12-27

The shared adapter now executes the SDK tool callable once without result
conversion, waits for the original governed value to complete audit/undo,
then uses SDK metadata conversion and projects explicit execution errors or
outcomeUnknown into isError=true. Ordinary business lists or strings are not
classified by searching their content. Legacy list/text failures have internal
carriers; JSON shapes are retained. Unknown list failures add outcomeUnknown
and the existing verify-before-retry note to their error item. Audit keeps
summary-only error/unknown metadata and does not record false failure undo.
This corrects implementation of the existing outcome contract; no authorization
switch, approval gate, audit bypass or automatic retry was introduced.

The new test_mcp_execution_outcomes.py regressions fail against this repository's
pre-fix HEAD. They cover explicit unknown without an error field, null and
nested item-error successes, raw value compatibility and real stdio sessions.
A synthetic mutation checks durable pending intent before its one execution,
final audit status and no undo on failure. Synthetic failures use this tool's
own existing exception classification; no production requests or faults are
involved. Read-only previews have no uncertain-exception handler and skip that
specific case while still testing explicit unknown result projection. These
are local protocol tests, not newly claimed live platform acceptance.

Release validation for 0.16.2: 419 passed in 65.76s (0:01:05). Ruff, Bandit (zero Medium+)
and all five root gates passed. Fresh outside-checkout wheel installation with
site-packages imports and the resolved MCP SDK passed the outcome suite;
additional declared-return-schema regressions passed in source and installed
environments. This is local protocol evidence, not new live platform testing.


## CLI input and current documentation — 2026-12-29

Current installation examples and capability claims were reviewed separately
from historical verification records. Vendored governance source, platform
operations, authorization, risk levels, budgets and undo design are unchanged.
Full release validation and actual channel acceptance are recorded separately.

Release-candidate validation after the 0.16.3 bump: the locked full
suite passed (457 collected cases), Ruff passed, and Bandit reported zero
Medium-or-higher findings. A fresh outside-checkout installation of the built
wheel matched all Python source hashes and passed the MCP outcome tests.
All 35 tool suites and all five handbook gates passed for this batch.
