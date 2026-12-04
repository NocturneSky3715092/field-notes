# Node.js Health Check Endpoint: Production Metrics for Logistics Agent Retry Attribution

A useful production health check endpoint should distinguish admission readiness from process liveness, while metrics and logging explain which shipment-planning attempts are consuming the latency and cost budget. Start with separate checks and one ledger of agent attempts. In a proposed alert, the operator sees an exhausted completion-latency budget, a growing queue, and repeated attempts attached to the same shipment job. Those are investigation fields, not a report of an actual incident.

TL;DR: For an Express service, define `/live` as a shallow process check and `/ready` as an admission decision; reserve `/health` for a documented compatibility contract. Measure agent-loop latency and attributable work separately. A successful probe cannot establish that a logistics workflow completed, and a failed dependency check should not automatically become a reason to restart every worker.

The operational question is who pays for the attempts that never produce a usable route. Keep that question visible from the first alert through the final accounting record.

## What should have fired before the completion page?

Work backward from the shipment job. A proposed service objective could measure the fraction of accepted jobs that reach an explicitly defined usable outcome within a deadline, with cancellation and terminal failure handled by a written policy. Choose the target with the logistics owner; there is no measured latency distribution here from which to derive a defensible deadline or percentage. Probe availability is a separate objective because an agent can answer a shallow request while its useful work falls behind.

Count the attempts.

For each job, record queue delay, total elapsed time, attempt count, and the usage attributed to each attempt. Define total elapsed time from admission to terminal outcome, including waiting and backoff, and retain attempt duration separately so that adding overlapping operations cannot accidentally manufacture a larger wall-clock duration. A retry that succeeds still consumes resources; a retry that fails still belongs to someone. Attribute both to the originating job and tenant in the accounting record, while using bounded categories such as operation and outcome for aggregate metrics.

An earlier warning should expose a sustained increase in attempts per completed job or queue age before it becomes an SLO page. Neither signal alone proves failure: a legitimate burst can increase queue age, and a changed workflow can increase attempts. Correlate the warning with completion throughput and the remaining latency budget. The warning earns its place only if it gives an operator time to act.

For capacity planning, use an explicitly hypothetical workload: 10 admitted jobs per second and 3 attempts per job imply 30 attempts per second before counting probes or bookkeeping. That is arithmetic, not a benchmark. If the attempt count rises to 6, the same admission rate implies 60 attempts per second; a readiness rule based only on incoming requests would miss that doubled demand. To estimate occupied execution slots, multiply attempt throughput by measured mean attempt duration, then account for the concurrency limits and scheduling behavior of the actual worker. Validate the estimate under load before turning it into an admission threshold.

## What should a production health check endpoint report as ready or live?

For an Express application, register these contracts in its routing layer, but keep their policy independent of the framework. The proposed `/live` handler answers whether the process can serve the probe, without contacting the agent's external dependencies. A successful response is deliberately narrow evidence. A blocked request loop may prevent even this response, so configure probe timeouts and failure thresholds deliberately instead of interpreting one late response as a complete diagnosis.

Let `/ready` answer whether this instance should receive new work. Its policy should include startup completion, draining state, and a bounded local capacity decision. If dependency state affects admission, consume a bounded, refreshed observation with an explicit freshness limit; sending a fresh paid agent request from every probe turns the monitoring system into another source of work and makes failure amplification harder to reason about. Treat stale observations according to an explicit policy and expose their age to operators.

Keep it cheap.

If an existing monitor needs `/health`, document whether it aliases admission readiness or provides a diagnostic response. Do not let a combined response silently control both traffic removal and restart decisions. The surrounding platform must be configured to consume these meanings; a path name does not enforce them. During shutdown, mark the instance unready, coordinate admission with the worker, and apply a bounded drain policy to already accepted jobs. Readiness changes alone do not cancel in-flight work.

That boundary matters for cost attribution. Removing traffic from an instance does not erase its outstanding attempts, and restarting a worker does not settle whether an external operation completed. Record an attempt's identity before dispatch, use an operation-specific deduplication policy where supported, and reconcile uncertain completion before charging the job or dispatching replacement work. These are application design requirements, not guarantees supplied by a probe.

## Instrument the state change and the attempt boundary

The following Go example isolates the probe policy for review. It is a companion implementation of the contract, not Express middleware; an Express handler needs the same state transitions in its own process. Initialize readiness conservatively, connect it to startup and draining, and supply a measured capacity decision. This snippet intentionally contains no dependency calls or agent execution.

```go
package probes

import (
    "net/http"
    "sync/atomic"
)

type State struct {
    Started  atomic.Bool
    Draining atomic.Bool
    Capacity atomic.Bool
}

func (s *State) Handler() http.Handler {
    mux := http.NewServeMux()
    mux.HandleFunc("/live", func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Cache-Control", "no-store")
        w.WriteHeader(http.StatusOK)
    })
    mux.HandleFunc("/ready", func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Cache-Control", "no-store")
        if !s.Started.Load() || s.Draining.Load() || !s.Capacity.Load() {
            w.WriteHeader(http.StatusServiceUnavailable)
            return
        }
        w.WriteHeader(http.StatusOK)
    })
    return mux
}
```

The zero values reject admission until startup and capacity are explicitly enabled. The atomic fields make individual reads and writes safe; they do not provide one coherent snapshot across all three fields or reserve a worker slot. Production admission must enforce capacity at the point where work is accepted, and shutdown must serialize that acceptance with draining.

A probe cannot reserve capacity.

Use aggregate metrics to locate the change: a counter for attempts by bounded outcome, a histogram for completed-job latency, a separate histogram for attempt duration, and a gauge for current admitted work. OpenTelemetry's metrics concepts describe these instrument families and aggregation; select histogram boundaries around the eventual SLO deadline rather than copying arbitrary buckets. Keep tenant identifiers, shipment identifiers, and attempt identifiers in controlled records used for investigation and accounting instead of creating an unbounded family of metric series.

For the accounting record, distinguish observed usage, estimated monetary cost, and reconciled charges.

An absent usage field means unknown, not zero.

Choose a consistent currency and valuation version for estimates, reconcile against the authoritative billing source, and ensure replaying a completion event cannot add the same attempt twice. None of this requires publishing a unit price. It requires a stable attribution key. Consider a hypothetical cancellation after dispatch: the job ends locally, but the attempt record must remain unresolved until evidence establishes its outcome and attributable usage. Deleting it would make the dashboard look cleaner by losing the very work the accounting system needs to explain. Retain the uncertainty explicitly and give reconciliation an owner; don't replace missing evidence with a successful probe result.

Log readiness transitions with a reason, the previous state, the new state, and an instance identifier. Log attempt completion with the job correlation identifier, attempt identifier, duration, outcome, and usage status; apply retention and access controls appropriate to shipment data. Avoid copying shipment addresses or full agent prompts into routine diagnostics. RFC 5424 provides severity semantics, but a severity label does not define paging policy: routine draining can be informational while an unresolved accounting inconsistency needs a separate operational response.

Before rollout, exercise startup, saturation, dependency timeout, recovery, and shutdown under representative load. Check that every dispatched attempt remains attributable after cancellation, that duplicate completion delivery does not double-count usage, and that the probe handlers do not initiate external work. During a staged deployment, compare completion latency, attempts per job, and accounting completeness with the previous deployment. Keep rollback tied to those outcomes as well as admission behavior.

## Budget for ownership and false positives

The buy-versus-build decision concerns the pipeline behind these signals, not the spelling of an endpoint. Require a demonstration of the same shipment job across retries, cancellation, and reconciliation before assigning ownership. A dashboard that displays a total without explaining unattributed work leaves the platform team holding the accounting risk.

| Operating choice | Work the platform team retains | Decision criterion |
| --- | --- | --- |
| Buy a managed telemetry pipeline | Instrumentation, attribution rules, retention decisions, and incident policy | Verify exportability, access controls, and the handling of missing usage |
| Build and operate the pipeline | Storage, ingestion capacity, upgrades, recovery, and attribution rules | Fund operational ownership and test recovery within the service objective |

These are responsibility boundaries to verify, not claims about a particular service. The trade-off is operational ownership: managed operation can reduce infrastructure work while creating migration and contract constraints; operating the pipeline directly gives the team control over deployment and retention while adding another system to its on-call scope. A limitation of either approach is that telemetry cannot reconstruct usage that the application never recorded. Model peak attempt volume and retention before comparing either option.

Average volume hides retry pressure.

Finally, replay candidate alert thresholds against representative workload traces, including legitimate dispatch bursts and planned drains. If readiness flips too readily, traffic shifts between instances and the remaining workers may inherit additional queueing. If the completion page fires for brief, recoverable variation, operators spend attention without improving the shipment outcome. Both consequences belong in the threshold review.

Use persistence and separate recovery criteria where the replay supports them, and evaluate SLO budget consumption over both short and longer windows. Select the windows from the operational response time and workload rather than presenting an unsupported universal value. Record which action each alert permits: inspect attribution gaps, reduce admission, or investigate repeated attempts. A page without an available action deserves scrutiny.

The acceptance test is concrete: an operator can connect a threatened shipment outcome to its attempts, distinguish unavailable admission from an unhealthy process, and explain the resources consumed before changing traffic or restarting workers. Set the threshold low enough to preserve that response window, then account for the false pages it creates. Operator attention is finite capacity too.

## References

OpenTelemetry's metrics concepts support the discussion of counters, gauges, histograms, and aggregation. RFC 5424 supplies the cited log-severity terminology. The probe contracts, accounting boundaries, and hypothetical capacity calculation above are proposed engineering policies, not measured results or claims that either reference mandates these endpoint meanings.

## Further reading

- OpenTelemetry: Metrics signal concepts — https://opentelemetry.io/docs/concepts/signals/metrics/
- RFC 5424: The Syslog Protocol — https://datatracker.ietf.org/doc/html/rfc5424
