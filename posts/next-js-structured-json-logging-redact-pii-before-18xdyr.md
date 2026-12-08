# Next.js Structured JSON Logging: Redact PII Before Support Pipeline Rollbacks

Rollback is only useful if support can still search the nightly pipeline's evidence after the application changes back. Short answer: for Next.js Server Action and API route logging, redact PII before sending structured JSON to the log endpoint, using a small, versioned event contract that both the current and rollback releases can emit and search. Treat delivery changes as separately reversible configuration.

For a Next.js Server Action or API route running in Node.js, the proposed call site is the same: collect bounded operational fields after the pipeline operation reaches a known outcome, pass them through that contract, and send the resulting structured JSON to a controlled log endpoint. The Go example below specifies the preventative sender path; it is a reference implementation of the boundary, rather than framework-specific handler code.

## How should a Server Action or API route redact structured JSON?

Consider a hypothetical production review: a customer support pipeline has completed its nightly import, an application release is being rolled back, and support needs to distinguish a failed import from a successful retry. The scenario is a design exercise, with no measured incident results. The useful lesson is that a searchable record must describe the pipeline operation independently of whichever release happens to be serving requests when somebody investigates it.

Keep the evidence.

Don't preserve customer content just to make debugging convenient.

The proposed event has a schema version, an opaque run identifier, an attempt number, a bounded operation name, an outcome, a deployment revision, and an emission timestamp. A run identifier joins the application event to the nightly pipeline; the attempt number separates a rerun from its predecessor. The revision tells an investigator which implementation emitted the record. These are proposed fields, not a claim that a logging standard requires this exact schema. A timestamp alone is too weak a search key for this job because the search must distinguish attempts and revisions as well as time.

A rollback review therefore needs two checks: can the older release still write acceptable events, and can the investigation query still find records written by both releases? A successful deployment reversal answers neither question by itself. Keep existing field meanings stable through the rollback window, add optional fields when useful, and give an incompatible event shape a new version with an explicit search plan. Deleting the old decoder as soon as a rollout succeeds would defeat that plan while old records remain relevant.

The feature-toggle reference describes separating deployment from release and the carrying cost of toggles. Apply that distinction here by controlling the delivery destination independently of the application feature, while recording which configuration revision was active. A switch should have an owner and a removal condition; otherwise, the team is committing to additional combinations that it must keep testing.

## Redaction belongs before the first delivery attempt

For customer support data, a useful default is to omit ticket bodies, customer email addresses, request headers, cookies, and raw exception text. A recursive key blacklist leaves a difficult review problem: the same sensitive value can appear under a different key or inside a string. An explicit output type makes the review smaller because the sender can serialize only the fields that the type contains.

That boundary still needs scrutiny. An identifier called a run ID is not safe if somebody populated it with an email address. Generate an opaque identifier for the pipeline operation, restrict who can resolve it to customer records, and establish retention for that mapping. Opaque identifiers can remain linkable data; they do not make a payload anonymous.

The example deliberately accepts neither the request body nor an error message. Its caller maps an operation result into one of two outcomes and supplies a service-generated run ID. The enum checks reject unexpected labels before any network request is constructed. A deployment revision must come from deployment metadata, never from customer input. This is a narrow contract, and its narrowness is the privacy control.

## A bounded sender makes the failure path reviewable

This Go package shows one synchronous delivery attempt. The endpoint and transport are trusted application configuration: require an HTTPS destination approved for operational data and a client with authentication configured outside the event. Keep credentials out of the URL. The one-second timeout is an illustrative policy choice, not a measured latency target; choose the actual bound from the caller's latency budget.

The limitation is durability: this sender is not suitable for mandatory audit evidence.

```go
package pipelineaudit

import (
    "bytes"
    "context"
    "encoding/json"
    "errors"
    "net/http"
    "time"
)

type Event struct {
    SchemaVersion int    `json:"schema_version"`
    RunID         string `json:"run_id"`
    Attempt       int    `json:"attempt"`
    Operation     string `json:"operation"`
    Outcome       string `json:"outcome"`
    Revision      string `json:"revision"`
    EmittedAt     string `json:"emitted_at"`
}

func Emit(ctx context.Context, client *http.Client, endpoint string,
    runID string, attempt int, revision string, outcome string) error {
    if client == nil || runID == "" || revision == "" || attempt < 1 {
        return errors.New("invalid event metadata")
    }
    if outcome != "succeeded" && outcome != "failed" {
        return errors.New("invalid pipeline outcome")
    }

    // Metadata must be service-generated, without customer content.
    event := Event{
        SchemaVersion: 1,
        RunID:         runID,
        Attempt:       attempt,
        Operation:     "nightly_support_import",
        Outcome:       outcome,
        Revision:      revision,
        EmittedAt:     time.Now().UTC().Format(time.RFC3339Nano),
    }
    payload, err := json.Marshal(event)
    if err != nil {
        return errors.New("event encoding failed")
    }

    sendCtx, cancel := context.WithTimeout(ctx, time.Second)
    defer cancel()
    req, err := http.NewRequestWithContext(sendCtx, http.MethodPost,
        endpoint, bytes.NewReader(payload))
    if err != nil || req.URL.Scheme != "https" || req.URL.Host == "" ||
        req.URL.User != nil {
        return errors.New("invalid logging destination")
    }
    req.Header.Set("Content-Type", "application/json")

    // Reject redirects so an event cannot move to another destination.
    sender := *client
    sender.CheckRedirect = func(*http.Request, []*http.Request) error {
        return http.ErrUseLastResponse
    }
    resp, err := sender.Do(req)
    if err != nil {
        return errors.New("event delivery failed")
    }
    defer resp.Body.Close()
    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        return errors.New("event delivery rejected")
    }
    return nil
}
```

A successful HTTP response here means that the configured receiver accepted this request under its contract; it does not establish that an investigator can already search the record. Define that acknowledgement contract at the receiver, then verify search visibility separately. The function also provides no durable buffering or retry guarantee. Those responsibilities need explicit ownership in the surrounding application.

The caller must handle the returned error without logging the original payload or recursively calling the same failing sender. For diagnostic events, a proposed policy is to increment a bounded delivery-failure counter and preserve the pipeline result. For events that gate a business operation, use a durable handoff whose acknowledgement is part of that operation's success criteria. Quietly turning this example into a synchronous mandatory dependency would change the application's availability model.

## Compare ownership before choosing a delivery mechanism

The appender reference is useful because it treats output delivery as a component with its own lifecycle and failure concerns. That separation matters more than the brand of the eventual search system: the platform team needs to know who owns saturation, replay, and rollback compatibility before it can assign an on-call burden.

| Delivery choice | Buy-versus-build responsibility | Rollback condition to demonstrate |
| --- | --- | --- |
| Direct application sender | Build and maintain validation, timeout handling, and delivery metrics | Both releases emit accepted events to the selected destination |
| Team-operated collector with durable buffering | Build or operate queue capacity, access controls, upgrades, and recovery | Buffered records remain readable after collector and application reversals |
| Managed ingestion service | Buy ingestion operations while retaining schema, access, export, and contract testing | Exported evidence and search fields remain usable through a destination change |

This is an ownership comparison, not a product ranking. A collector can remove delivery work from handlers, but its queue becomes another capacity and recovery responsibility; outsourcing ingestion can change that responsibility without outsourcing the team's decisions about sensitive data or query compatibility. Evaluate those boundaries against staffing and the required recovery behavior. Price alone cannot establish rollback safety.

The trade-off is operational ownership. Someone still has to recover the queue.

Capacity starts with the pipeline's burst, not its nightly average. For an illustrative planning exercise, assume 50 events per second during a 600-second receiver interruption, with an average serialized size of 800 bytes. That is 30,000 events and 24,000,000 payload bytes before queue metadata, indexing, replication, or headroom. These are assumptions for sizing, not observed workload measurements. A durable buffer needs a bounded disk budget and an explicit overflow policy, while any receiver recovering from that interruption needs enough spare throughput to drain the backlog alongside new events.

Then write an SLO for the thing support actually needs: the fraction of expected pipeline events searchable within an agreed delay. Measure delivery failures, queue age where applicable, and search visibility separately. Avoid run IDs as metric labels; retain them as searchable event fields so the metrics system does not inherit one time series per pipeline run.

## Rehearse reversal against the evidence contract

A useful release test writes a failed attempt and a successful retry for one synthetic support run, switches the application revision, and verifies that a query by run ID returns both attempts with their outcomes intact. Use synthetic fixtures containing recognizable email and ticket-body sentinel values; assert that neither the emitted JSON nor the captured delivery-error path contains those sentinels. An allowlist deserves an executable check, especially when someone later proposes adding an exception field.

Exercise a receiver timeout, a rejected request, a redirect, and an interrupted sender. Confirm that each produces the intended failure signal, that redirects are refused, and that a retry policy, if added, has a stable event identity and a documented duplicate-handling rule. A request can reach the receiver even when its acknowledgement never reaches the sender. Without that case in the rehearsal, a rollback investigation may mistake duplicate delivery for a second pipeline attempt.

Search the records after the rollback too.

This advice has limits. A small diagnostic stream may justify the direct sender if bounded loss is acceptable. If the records are required audit evidence, the sample's in-memory handoff is insufficient: specify durable acceptance, retention, and access controls before choosing a delivery path. If a schema change cannot be expressed additively, preserve the old read path or migrate the historical evidence with a tested reconciliation procedure. The release is ready only when the support workflow can reconstruct the nightly run across the reversal, with sensitive content excluded and delivery loss visible.

## Sources

References for the release-control and appender design concepts discussed above:

- Martin Fowler, Feature Toggles: https://martinfowler.com/articles/feature-toggles.html
- Logback manual, Appenders: https://logback.qos.ch/manual/appenders.html
