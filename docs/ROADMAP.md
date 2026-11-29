# Spindle Roadmap

**Approach:** code first. M0 builds a **walking skeleton**: the thinnest version of Spindle that works end to end, run as a single node. Its data types are Go structs marked as an unstable `v0` draft. The schemas, timing constants and interfaces are written down in **M1**, based on what that code shows. The security and edge-proxy failover decisions move to just before staging, when they're actually needed.

## Guiding rules for M0
- **Schemas grow with the code.** Types live in `internal/api/v0`, are encoded as plain JSON, and are explicitly unstable. Change them freely.
- **Constants are flags.** Heartbeat interval, lease TTL, overlay CIDR, IP cooldown and stream limits are CLI/config values for now, so you can try different settings before fixing defaults.
- **Interfaces come later.** Write concrete code first. Extract `RuntimeDriver`, `TunnelProvider`, `MetadataPoller` and `ClusterStore` once two uses or a test need them.
- **Write down what you learn.** Keep a living `docs/design-notes.md` with schema and timing observations. It becomes the input to the M1 design documents.

---

## Milestones

| Milestone | Goal | Exit criteria |
|---|---|---|
| **M0 — Walking Skeleton** | One binary, one node: app spec → placement → container → health check → proxied HTTP | `spindle apply` of a sample app serves traffic through the proxy; design notes exist |
| **M1 — Formalize & Multi-Node Core** | Freeze `v1` schemas, constants and interfaces; add multi-node support, WireGuard, preemption; local verification | Scale-up, health-failure and preemption flows pass in the netns harness with 0 dropped requests |
| **M2 — Hardening & Staging Chaos** | Security model, real-cloud staging cluster, STG-01 through STG-06 | All STG scenarios pass |
| **M3 — Rollout Gates** | Gates 1–3 | Each gate signed off |

## Labels
- **Type:** `type:epic`, `type:spike`, `type:feature`, `type:test`, `type:adr`, `type:chore`, `type:infra`
- **Area:** `area:store`, `area:scheduler`, `area:agent`, `area:runtime`, `area:wireguard`, `area:ipam`, `area:proxy`, `area:imds`, `area:security`, `area:observability`, `area:testing`, `area:ci`
- **Priority:** `P0`, `P1`, `P2`

The new `type:spike` label marks time-boxed exploration where the output is knowledge and notes, and the code may be thrown away.

---

## M0 — Walking Skeleton

| # | Title | Labels | Depends on |
|---|---|---|---|
| 0.0 | **Epic: Walking Skeleton** | `type:epic` | — |
| 0.1 | Minimal scaffold: Go module, `cmd/spindle`, Makefile, CI (build, test, lint) | `type:chore` `P0` | — |
| 0.2 | Embedded NATS/JetStream starts inside `spindle`; create the streams and KV buckets with placeholder settings; persist to a data directory | `area:store` `P0` | 0.1 |
| 0.3 | Draft `v0` Go types (AppSpec, Node, Replica, a few events) as JSON; marked unstable | `area:store` `P0` | 0.2 |
| 0.4 | `spindle apply -f app.yaml` and `spindle scale`: write to `apps_spec` and publish events | `type:feature` `P0` | 0.3 |
| 0.5 | Single-node "scheduler": watch `apps_spec`, write `replicas_state` assigned to the local node (no pools, no capacity checks yet) | `area:scheduler` `P0` | 0.3 |
| 0.6 | Agent + Docker: watch replicas assigned to this node, run or stop containers, HTTP health check, write `actual_state` | `area:agent` `area:runtime` `P0` | 0.5 |
| 0.7 | Plain-HTTP proxy: watch `replicas_state`, route by host to `healthy` replicas, eject unhealthy ones | `area:proxy` `P0` | 0.6 |
| 0.8 | End-to-end smoke test: sample app → `apply` → `curl` through the proxy → `scale 0` | `type:test` `P0` | 0.7 |
| 0.9 | Spike: heartbeat and lease using KV TTL; constants as flags; record findings | `type:spike` `area:store` `P1` | 0.2 |
| 0.10 | Spike: wireguard-go/netstack tunnel between two `spindle` processes; record findings | `type:spike` `area:wireguard` `P1` | 0.1 |
| 0.11 | Spike: mock IMDS server and AWS/GCP spot-notice polling; record findings | `type:spike` `area:imds` `P2` | 0.1 |
| 0.12 | Living `docs/design-notes.md`: schema, timing and interface observations from 0.2–0.11 | `type:chore` `P1` | — |

## M1 — Formalize & Multi-Node Core

*Formalize (inputs come from M0)*
| # | Title | Labels | Depends on |
|---|---|---|---|
| 1.1 | ADR: `v1` event and KV schemas, subject hierarchy, versioning (promote `v0`) | `type:adr` `area:store` `P0` | M0 |
| 1.2 | ADR: Timing and sizing constants (heartbeat, TTL, CIDR, cooldown, NODE_HEALTH limits) | `type:adr` `P0` | 0.9 |
| 1.3 | Extract interfaces `RuntimeDriver`, `TunnelProvider`, `MetadataPoller`, `ClusterStore`, `Clock` | `type:chore` `P0` | M0 |
| 1.4 | Deterministic test harness: clockwork plus an embedded NATS fixture | `type:test` `area:testing` `P0` | 1.3 |

*Multi-node core*
| # | Title | Labels | Depends on |
|---|---|---|---|
| 1.5 | Node registration, heartbeats, lease monitor, `lease.expired`, replicas marked orphaned | `area:agent` `area:scheduler` `P0` | 1.2, 1.3 |
| 1.6 | Scheduler: pool filtering, fail-closed isolation, CAS capacity reservation, expected-sequence placement | `area:scheduler` `P0` | 1.1, 1.5 |
| 1.7 | Reconciler: compare desired vs. healthy replicas, replace unhealthy or orphaned ones, drain on scale-down | `area:scheduler` `P0` | 1.6 |
| 1.8 | IPAM: /32 overlay IPs with a reclamation cooldown | `area:ipam` `P0` | 1.1 |
| 1.9 | WireGuard `TunnelProvider` and peer lifecycle (`active` → `draining` → revoked → cooldown) | `area:wireguard` `P0` | 0.10, 1.8 |
| 1.10 | Proxy routes over the WireGuard overlay; in-flight sockets kept during drain | `area:proxy` `P0` | 1.9 |
| 1.11 | Preemption flow: real IMDS poller → drain → proxy ejection → SIGTERM → reschedule | `area:imds` `area:agent` `P0` | 0.11, 1.7, 1.10 |
| 1.12 | ACME automatic TLS on the proxy | `area:proxy` `P1` | 0.7 |
| 1.13 | Basic `/metrics` endpoint | `area:observability` `P1` | — |
| 1.14 | containerd driver / Azure poller | `area:runtime` `area:imds` `P2` | 1.3 |

*Local verification*
| # | Title | Labels | Depends on |
|---|---|---|---|
| 1.15 | Deterministic tests: lease expiry and races between simultaneous scale requests and CAS updates | `type:test` `P0` | 1.4, 1.6 |
| 1.16 | `ip netns` harness (`ns-control`, `ns-edge`, `ns-spot-1`, `ns-ondemand-1`) | `type:test` `P0` | — |
| 1.17 | netns end-to-end: tunnels, IPAM, route cleanup; zero dropped requests during a mock-IMDS drain | `type:test` `P0` | 1.16, 1.11 |

## M2 — Hardening & Staging Chaos
- 2.1 ADR: Node join authentication, NATS subject RBAC, secrets storage → implement it
- 2.2 ADR: Edge proxy high availability (single edge for the MVP, plus a roadmap)
- 2.3 Staging infrastructure as code and cloud-init bootstrap
- 2.4 k6 load harness
- 2.5–2.10 One issue each for STG-01 through STG-06
- 2.11 Edge-side active health probes (needed for STG-04)

## M3 — Rollout Gates
- 3.1 Gate 1: Single-VM canary (< 2% CPU, < 60MB RAM, ACME TLS)
- 3.2 Idle resource profiling and tuning
- 3.3 Gate 2: 72-hour soak test with a chaos churn driver (P99 proxy overhead < 3ms)
- 3.4 Gate 3: Fail-closed pool validation, NODE_HEALTH bounds, audit log, full metrics

---

## Process
Epics and issues are created **one milestone at a time**:

1. When a milestone is wrapping up, open a **Planning: M&lt;n&gt;** GitHub Discussion to review what was learned (especially [`design-notes.md`](design-notes.md)).
2. Update this roadmap in a PR with the agreed changes.
3. Create the next milestone, epic, and sub-issues.

Current milestone: **M0 — Walking Skeleton** ([epic #1](https://github.com/bloveless/spindle/issues/1)).
