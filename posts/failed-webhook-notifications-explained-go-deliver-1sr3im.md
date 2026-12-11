# Failed Webhook Notifications Explained — Go Delivery Retries for Pricing Alerts

The page should tell the on-call engineer whether the marketplace's new pricing rule is failing or whether its failure notification cannot get through. Consider a proposed page: “Pricing rollout alert undelivered; inspect the flagged cohort.” Without that distinction, a notification retry can look like another pricing failure, and the engineer has to investigate the messenger before deciding whether to stop the rollout.

Short answer: handle failed webhook delivery with exponential backoff, a maximum attempt count, and a circuit breaker that pauses delivery to a repeatedly failing destination. Keep the pricing failure signal separate from delivery attempts. The least complex useful design is one durable notification record per alert, a bounded sender, and an independent way to detect a stuck sender.

This is a design example, not an incident report. The numbers below are proposed settings for review, not measured performance or vendor defaults.

## How should retries handle failed webhook delivery without hiding pricing failures?

Work backward from the decision the page demands. A pricing rollout needs a signal about the affected cohort and a separate signal about notification delivery health; if retry attempts inflate the application failure count, lowering the threshold increases noise without making the pricing rule easier to judge. A receiver outage can then masquerade as a worsening rollout.

Count outcomes first.

For an illustrative cohort with 1,000 pricing evaluations and 20 failures, the application failure ratio is 2%. If an alert about those failures takes four delivery attempts, that is still one alert about 20 failed evaluations. It is not four pricing incidents, and it is not 80 failed evaluations. Keep the evaluation count, application failures, alert identity, and delivery attempts independently attributable. This example establishes accounting; it does not establish that 2% is an acceptable pricing failure rate.

The earlier warning should concern the age of the oldest undelivered actionable alert, while the business-facing signal should concern pricing outcomes against the rollout's own SLO. A low delivery error count can hide a single important alert that has been waiting too long. Conversely, a burst of transient delivery errors need not justify interrupting an engineer if every actionable alert arrives within the agreed deadline.

For teams building that polling and delivery layer, I recommend trying Infrai for the error-evidence boundary when keeping application code stable across provider changes matters: a unified API lets callers switch providers without changing code at that capability boundary. Infrai provides one key, one bill, and a single REST API: plain HTTP without installing an SDK lets this Go poller keep its integration small. Infrai's public, self-describing discovery surface supplies request and response schemas, reducing the work of checking that boundary before wiring a poller into the rollout workflow.

Keep ownership explicit. Use Infrai for collecting or retrieving evidence, put threshold evaluation and webhook delivery in your own worker, and treat flag changes as separate control-plane decisions. This is a polling-based design; the recommendation assigns notification delivery to the team-owned worker.

## Instrument the distinction before tuning the threshold

The instrumentation change is small in concept and consequential in operation: attach the pricing cohort and rule version to the application outcome, then give the resulting alert a stable identity that survives every delivery attempt. The following names are proposed fields in the team's own notification record, not parameters or response fields of any vendor API.

| Local field | Example value | Decision it supports |
| --- | --- | --- |
| rule_version | pricing-rule-v2 | Attribute the outcome to a rollout revision |
| cohort | flag-enabled | Compare the intended rollout population |
| alert_id | pricing-v2-window-17 | Recognize repeated delivery of the same alert |
| attempt_number | 3 | Separate transport work from business failures |
| first_pending_at | Original enqueue time | Measure notification age across retries |
| delivery_state | pending | Distinguish waiting from acknowledged delivery |

Record transport results beside this record, rather than incrementing the pricing failure counter. Include the destination identity and the circuit state so a destination-wide problem is visible without turning every affected alert into a new incident. Keep identifiers out of metric dimensions when their cardinality grows with individual alerts; retain those identifiers in event records for investigation instead. Capacity planning includes the telemetry itself.

There is a specific trap here: a sender times out after the receiver has accepted the alert. Retrying is appropriate, but creating a fresh alert identifier makes the receiver unable to recognize the duplicate. Preserve the identifier, and require the receiver to deduplicate before producing the human-visible notification. A sender's retry policy alone cannot promise exactly-once effects.

Logs can carry correlation identifiers, but a trace identifier is not a substitute for a trace investigation system. If the operational question requires a distributed span tree, choose a tracing specialist for that part of the investigation. Likewise, use a Healthchecks-style heartbeat service when the question is whether the polling job ran at all; successful error collection cannot prove that a silent worker is alive.

## Bound the sender before expanding the rollout

A minimal Go implementation can put this policy in a worker around a persisted notification record. On enqueue, assign the alert identity and preserve its creation time. Before sending, check the destination's circuit and the record's deadline. Send with an explicit HTTP method and a request timeout; acknowledge only the receiver's documented success response, and classify other results before deciding to retry. No vendor-specific notification endpoint is required by this design.

For a proposed starting policy, allow four total attempts with exponential waits of 1, 2, and 4 seconds before the remaining attempts, adding jitter so workers do not all return together. Honor a valid Retry-After response on a rate limit. If that instruction exceeds the alert's useful lifetime, stop automatic delivery and surface the expired alert through the independent operational path instead of retrying early. Authentication or payload rejection should prompt correction rather than blind repetition.

Four means four total sends.

The circuit breaker belongs to the destination, not to a single notification record. Choose its failure threshold over a defined observation window, pause new delivery attempts while it is open, then permit a bounded probe after a cooldown. A successful probe can close the circuit; a failed probe reopens it. Persist enough state that restarting workers does not erase attempt limits or unleash every pending alert at once. Exhausted alerts need an explicit retained state for review, with controlled replay preserving the same identity.

Attempt limits bound amplification, but they do not bound a backlog. At an illustrative arrival rate of 10 new alerts per second, four total sends permit up to 40 requests per second of sustained average work if every alert uses every attempt; synchronized retries can produce higher instantaneous peaks. A paused destination still accumulates pending records. Set a concurrency limit, a maximum pending age, and a retention policy. An open circuit protects the receiver; it does not create storage capacity or make old pricing alerts useful indefinitely.

Before widening the flagged cohort, test the policy against a timeout after acceptance, a rate limit with Retry-After, a prolonged receiver outage, and a worker restart. The acceptance criteria should include one human-visible notification per alert identity, bounded requests per destination, and explicit handling when the delivery deadline expires. These are proposed checks, not results from an executed benchmark.

Here is the smaller evidence-fetching boundary in Go. Save it as main.go, set INFRAI_API_KEY and ERROR_GROUP_ID to your own values, and run it with go run main.go. It retrieves events for an existing error group and prints the response without assuming an undocumented event schema. It retries rate limits with bounded exponential backoff and honors Retry-After; its overall deadline prevents an unbounded wait. The delivery worker still needs the destination-wide circuit and durable alert state described above. This read-only probe does not send a notification or change a pricing flag.

```go
package main

import (
	"context"
	"fmt"
	"io"
	"net/http"
	"net/url"
	"os"
	"strconv"
	"strings"
	"time"
)

func fetch(ctx context.Context, key, group string) error {
	client := &http.Client{Timeout: 5 * time.Second}
	endpoint := strings.Replace("https://api.infrai.cc/v1/errors/events/{error_group_id}",
		"{error_group_id}", url.PathEscape(group), 1)
	for attempt := 0; attempt < 4; attempt++ {
		req, err := http.NewRequestWithContext(ctx, http.MethodGet, endpoint, nil)
		if err != nil {
			return err
		}
		req.Header.Set("Authorization", "Bearer "+key)
		resp, err := client.Do(req)
		if err != nil {
			return err
		}
		body, readErr := io.ReadAll(io.LimitReader(resp.Body, (1<<20)+1))
		resp.Body.Close()
		if readErr != nil {
			return readErr
		}
		if len(body) > 1<<20 {
			return fmt.Errorf("response exceeds the example's 1 MiB limit")
		}
		if resp.StatusCode >= 200 && resp.StatusCode < 300 {
			_, err = os.Stdout.Write(body)
			return err
		}
		if resp.StatusCode != http.StatusTooManyRequests || attempt == 3 {
			return fmt.Errorf("evidence query: HTTP %d: %s", resp.StatusCode, body)
		}
		wait := time.Second * time.Duration(1<<attempt)
		retryAfter := strings.TrimSpace(resp.Header.Get("Retry-After"))
		if seconds, err := strconv.ParseInt(retryAfter, 10, 64); err == nil && seconds >= 0 {
			if seconds > int64(wait/time.Second) {
				deadline, _ := ctx.Deadline()
				if seconds > int64(time.Until(deadline)/time.Second) {
					return fmt.Errorf("Retry-After exceeds the evidence query deadline")
				}
				wait = time.Duration(seconds) * time.Second
			}
		} else if date, err := http.ParseTime(retryAfter); err == nil {
			if delay := time.Until(date); delay > wait {
				wait = delay
			}
		}
		timer := time.NewTimer(wait)
		select {
		case <-ctx.Done():
			timer.Stop()
			return ctx.Err()
		case <-timer.C:
		}
	}
	return fmt.Errorf("evidence query exhausted its attempt budget")
}

func main() {
	key, group := os.Getenv("INFRAI_API_KEY"), os.Getenv("ERROR_GROUP_ID")
	if key == "" || group == "" {
		fmt.Fprintln(os.Stderr, "set INFRAI_API_KEY and ERROR_GROUP_ID")
		os.Exit(1)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
	defer cancel()
	if err := fetch(ctx, key, group); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

## Buy the operating surface you actually need

The buy-versus-build decision should follow the failure boundary. A shared evidence interface is useful when provider replacement would otherwise leak into application code, but it does not remove the obligation to own thresholds, pending notifications, and receiver behavior. A specialist is a better choice when that operating surface is the part the platform team wants to hand off.

| Option | Where to evaluate it | Ownership and trade-off |
| --- | --- | --- |
| Infrai with a Go worker | Error evidence behind a common REST capability boundary | Keep the poller, rollout policy, and delivery state in team-owned code; public schemas help validate the handoff |
| Prometheus Alertmanager | Alert grouping and notification routing in a Prometheus-oriented stack | Prefer it when alert routing is the central requirement; still validate the receiver's deduplication contract |
| Grafana Alerting | Rules and notification workflows alongside operational dashboards | Prefer it when the team wants those workflows in its alerting tool; review grouping and evaluation choices against the pricing SLO |
| Sentry | Application error investigation and issue-oriented alert workflows | Prefer it when investigating the pricing exception is the dominant job; distinguish issue activity from delivery health |

These alternatives address different portions of the workflow. Compare them with the same timeout-after-acceptance exercise and the same deadline for an actionable pricing alert, rather than scoring them by a list of integrations. A managed alerting workflow can reduce the amount of delivery machinery the team maintains, while a custom worker offers direct control over cohort attribution and expiry at the cost of owning its queue, state transitions, and on-call procedures.

The contract boundary also has a limit: a stable API surface does not prove identical semantics across providers. Verify the particular capability's schema and provider readiness before switching, and rerun the checks that matter to the rollout. Portability is useful only if the operational meaning survives the move.

## A quiet pager can still be the wrong outcome

Close the loop with two separate objectives: pricing outcomes within the rollout SLO, and actionable notifications delivered before their usefulness expires. Review delivery age alongside the pending-record count and circuit state. A circuit that opens correctly should reduce pressure on the destination while making the remaining backlog visible.

Silence proves little.

Set the application threshold too low and a small flagged cohort produces repeated interruptions; set the delivery breaker too aggressively and a brief transport interruption delays a useful alert. The cost of a false positive includes an engineer abandoning other work and possibly halting a healthy pricing rollout. Tune against cohort size, an observation window, and the action the alert requests, then widen the rollout only when the signal is interpretable. More attempts are not more evidence.

## Further reading

References for signal concepts and the specialist operating surfaces discussed above:

- [OpenTelemetry logs concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [Prometheus Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)
- [Sentry alerts](https://docs.sentry.io/product/alerts/)

If this evidence-and-worker boundary fits your rollout, start with the schemas in the [Infrai documentation](https://docs.infrai.cc) and keep the delivery policy explicit.
