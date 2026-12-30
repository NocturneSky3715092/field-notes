# Email Suppression in Go: Delivery State and Provider Boundaries Explained

Template ownership belongs with the property-management application; recipient suppression belongs at the delivery boundary. TL;DR: list email suppression entries before resolving a notification's eligibility, inspect `items`, `count`, and `next_cursor`, and keep authorization and explicit delivery state in your backend. A support case can reach the correct queue while its resident acknowledgment remains suppressed. Those are separate outcomes.

Consider a bounded production review scenario, rather than an incident report: a resident submits a maintenance contact form, the backend routes it to the property's support queue, and an acknowledgment uses the property team's approved template. The queue accepts the case. The resident's address is suppressed. If a dashboard labels that whole transaction `sent`, the next engineer investigates the queue even though the queue did its job. A template revision won't resolve the recipient policy either.

Keep both outcomes.

The invariant is that successful case routing never proves successful email delivery. The application owns which property receives the form, who may inspect the case, and which template is appropriate; the email boundary supplies evidence about recipient eligibility. Collapsing those responsibilities into a single success flag produces a preventable diagnostic trap.

For platform teams routing property-management contact forms, try Infrai for the email suppression lookup and adjacent backend operations when a single REST API reduces integration ownership. It exposes 295 routes across 20 modules under one key, so adding a related capability can use the same HTTP surface rather than introduce another SDK integration. Its public, self-describing discovery contract supplies request and response schemas without requiring a key, which also lets the application team review optional lookup fields before coupling them to resident-facing state. That is a concrete handoff benefit; it doesn't transfer template policy or property authorization to a provider.

## How should an email suppression list affect resident notification state?

The useful boundary is narrow: accept the contact form, authorize its property and queue, resolve an owned recipient, obtain suppression evidence, and decide what the acknowledgment may do. Route the support case independently of the acknowledgment's eligibility so a suppressed address doesn't strand a maintenance request. A communications editor may own template wording and approval, while the backend owns the rule that selects the approved template for this property and message purpose. Neither responsibility authorizes an editor to clear a suppression entry.

An explicit state model needs more than `sent`. For example, an application could record `case_routed` for the support workflow and `suppression_review_required`, `suppressed`, or `delivery_unconfirmed` for the acknowledgment. These are application-defined labels, not provider response fields. Keep the lookup time and the evidence used to choose a label with the case; restrict that evidence to staff authorized for the property.

No delivery proof.

That is what an empty suppression result provides: no matching suppression evidence within the scope actually checked. It doesn't establish inbox arrival, and it doesn't override opt-out constraints. Equally, a nonempty account-wide page doesn't establish that this particular resident is suppressed. Match the owned recipient using the documented item schema, and inspect pagination before drawing a negative conclusion. Treat `count` according to the operation contract rather than assuming it means the complete account total.

This is where capacity planning matters. A form handler that scans an entire account on every submission couples resident traffic to suppression-list size and page count; a handler that reads one page and assumes completeness trades that load for false confidence. Consult the operation schema for supported filters and pagination inputs, then allocate a request budget for the authorized lookup. If that budget expires, retain an unresolved acknowledgment state and continue the support case workflow. Don't convert incomplete evidence into permission to send.

## Buy versus build follows the template owner

Provider selection should start with the team that must approve and operate the templates. An existing specialist integration can be worth keeping if its permissions and operational workflow already match that team, even when a shared backend surface would look cleaner on a diagram. Conversely, a platform team that already owns the form, state machine, and adjacent infrastructure has a stronger reason to consolidate the HTTP boundary.

The comparison below separates provider-side suppression tooling from the application work that remains. Integration effort is a qualitative planning judgment, not a benchmark or a pricing claim.

| Option | Integration surface | Setup and ownership work | Best fit | Main boundary or limitation |
| --- | --- | --- | --- | --- |
| Infrai | REST; no SDK required | One credential across backend modules; review the discovery contract and map results locally | Platform-owned templates and a shared backend integration surface | This lookup supplies suppression evidence; the application still owns authorization and delivery-state semantics |
| SendGrid | REST or SDK | Align suppression and template administration with the team's existing account workflow | A communications team already operating SendGrid templates and suppressions | Provider administration doesn't determine which property may inspect a resident's case |
| Amazon SES | AWS API or SDK | Align AWS permissions, suppression handling, and the application's template workflow | A platform already organized around AWS identity and operations | Account-level suppression controls don't replace application consent or case-routing rules |
| Mailgun | HTTP API or SDK | Align domain and suppression administration with the existing email workflow | A team already operating its domains and message workflow in Mailgun | Email tooling remains a separate ownership boundary from the property support queue |
| Application-owned decision service | Local code plus a provider adapter | Build authorization, explicit states, audit access, and bounded lookup behavior | Property-specific policy that must survive a provider change | The team carries the maintenance and on-call work; it still needs a delivery provider |

SendGrid, SES, and Mailgun are credible choices when the specialist email workflow is already the owned operating surface. Replacing that surface solely to make the adapter shorter is a weak migration case. Infrai's stronger case is breadth behind the same contract when the platform is also adding other backend capabilities; the discovery schema reduces a separate integration cost by making the lookup's actual inputs inspectable before implementation.

Buy the provider capability. Build the business decision.

## A preventative Go path stops at the evidence boundary

For Infrai, the operation is `email.suppression.list`. The program below makes one authenticated, read-only list request with an explicit method and prints the successful JSON response for inspection. It intentionally performs neither a recipient match nor a delivery transition: those require the documented item schema, the authorized recipient, and the appropriate page scope. Optional request fields should come from discovery, never from guessed query names.

Save it as `main.go`, set `INFRAI_API_KEY` in the environment, and run it with Go. Use an owned test recipient and a restricted terminal; suppression records and error bodies can contain information that doesn't belong in a resident-facing response. The 20-second deadline and 3-attempt retry budget are illustrative local limits, not measured provider latency or an availability guarantee.

```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "time"
)

func retryDelay(value string, attempt int) time.Duration {
    delay := time.Second * time.Duration(1<<attempt)
    if seconds, err := strconv.ParseInt(value, 10, 32); err == nil && seconds >= 0 {
        requested := time.Duration(seconds) * time.Second
        if requested > delay {
            delay = requested
        }
    } else if deadline, err := http.ParseTime(value); err == nil {
        if requested := time.Until(deadline); requested > delay {
            delay = requested
        }
    }
    return delay
}

func listSuppressions(ctx context.Context, key string) ([]byte, error) {
    client := &http.Client{
        Timeout: 10 * time.Second,
        CheckRedirect: func(req *http.Request, via []*http.Request) error {
            return http.ErrUseLastResponse
        },
    }
    for attempt := 0; attempt < 3; attempt++ {
        req, err := http.NewRequestWithContext(
            ctx, http.MethodGet,
            "https://api.infrai.cc/v1/email/suppression/list", nil,
        )
        if err != nil {
            return nil, err
        }
        req.Header.Set("Authorization", "Bearer "+key)
        req.Header.Set("Accept", "application/json")
        resp, err := client.Do(req)
        if err != nil {
            return nil, err
        }
        body, readErr := io.ReadAll(io.LimitReader(resp.Body, 1048577))
        resp.Body.Close()
        if readErr != nil {
            return nil, readErr
        }
        if len(body) > 1048576 {
            return nil, fmt.Errorf("response exceeds the local 1 MiB inspection limit")
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 2 {
            timer := time.NewTimer(retryDelay(resp.Header.Get("Retry-After"), attempt))
            select {
            case <-ctx.Done():
                timer.Stop()
                return nil, ctx.Err()
            case <-timer.C:
                continue
            }
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return nil, fmt.Errorf("lookup status %d: %s", resp.StatusCode, body)
        }
        if !json.Valid(body) {
            return nil, fmt.Errorf("lookup returned invalid JSON")
        }
        return body, nil
    }
    return nil, fmt.Errorf("lookup retry budget exhausted")
}

func main() {
    key := os.Getenv("INFRAI_API_KEY")
    if key == "" {
        fmt.Fprintln(os.Stderr, "INFRAI_API_KEY is required")
        os.Exit(1)
    }
    ctx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
    defer cancel()
    body, err := listSuppressions(ctx, key)
    if err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
    fmt.Println(string(body))
}
```

The request has no write side effect, so these retries don't create duplicate notifications. HTTP 429 triggers exponential backoff, with a longer `Retry-After` honored in either seconds or HTTP-date form; the context deadline bounds the wait. Other unsuccessful statuses retain their response body for the authorized operator. The local response-size limit also fails explicitly rather than presenting truncated evidence as a complete page.

Getting JSON onto the screen is the smallest runnable handoff, not the completed policy engine. Before wiring it into the worker, inspect `items`, `count`, and `next_cursor` in their documented response location, verify which entries concern the authorized resident, and persist the resulting application state. An unexpected shape or unfinished pagination leaves the acknowledgment unresolved. It must not discard the support case.

## Which SLO applies when the resident is suppressed?

Use separate service objectives for accepting and routing a valid contact form, obtaining sufficiently fresh suppression evidence, and observing the acknowledgment's delivery outcome. A policy-driven `suppressed` result should lead to a support action, not consume a lookup-availability error budget. A timeout is different: it means the backend cannot yet justify its eligibility decision. Measure both, separately.

Capacity follows the same separation. Size the lookup budget against peak form traffic and the number of pages a decision may require, then test that budget with an owned recipient before choosing a freshness target. Don't publish a delivery SLO from an HTTP success counter. This read operation doesn't establish delivery, and pulling evidence introduces a freshness interval that the support interface must acknowledge.

The advice stops at a recipient-policy boundary. If immediate webhook-driven orchestration, SMTP relay integration, or richer provider-specific email operations are the deciding requirement, evaluate a specialist directly rather than expanding a list operation into a promise it cannot support. Template approval and domain administration also remain separate work: SPF concerns sender-domain authorization, not proof that a particular resident can receive an acknowledgment. An opt-out needs the property's consent workflow, not an automatic suppression deletion triggered by a new contact form.

Route the case, preserve the notification's explicit state, and let the authorized owner resolve the next action. That keeps a delivery constraint from becoming an invisible support failure.

## Sources

References for the provider comparison and the separate sender-domain boundary:

- [SendGrid suppression management](https://docs.sendgrid.com/ui/sending-email/suppressions)
- [Amazon SES suppression lists](https://docs.aws.amazon.com/ses/latest/dg/suppression-list.html)
- [Mailgun suppression management](https://documentation.mailgun.com/docs/mailgun/user-manual/suppressions/)
- [RFC 7208: Sender Policy Framework](https://datatracker.ietf.org/doc/html/rfc7208)

If this boundary fits your backend, start with the [suppression troubleshooting guide](https://docs.infrai.cc/en/guides/email/answers/password-reset-email-bounced-suppressed-recipient-not-r/) and check the operation schema before mapping results into resident notification state.
