# Project API Key Cutovers: Protect Metered SaaS Usage Without Exposing Credentials

A spend ceiling changes the rotation decision: a small SaaS admin dashboard cannot promise uninterrupted requests and an absolute spending limit unless its backend decides what to admit before work begins. TL;DR: authorize project API key rotation on the server, keep credentials and provider responses out of the browser, and preserve customer usage attribution across the credential change. HTTP success alone does not establish a successful business transition.

For a developer tools service preparing metered customer invoices, the interesting boundary is the interval between approving a new credential and knowing which credential workers actually use. Consider a hypothetical production review: one customer generates 60 requests per second, and rotation pauses admission for 120 seconds. That creates 7,200 requests to refuse or defer. These are planning inputs, not observations. A dashboard button that appears successful says nothing about that queue, the customer's remaining spending allowance, or the invoice that will eventually arrive.

Keep attribution stable.

The lesson from this scenario is an invariant: the customer and project own the usage record; the credential authenticates an attempt. Replacing a credential must not create a new customer, reset a spending allowance, or cause a previously recorded operation to become billable again. Otherwise, credential maintenance becomes an accounting event by accident.

## How should a small SaaS dashboard rotate a project API key?

Treat the dashboard as a control surface with a deliberately small answer: the requested project, the operation's status, and a safe reference for support. The browser should submit intent through an authenticated application session. The backend must validate that session, enforce project membership and permission to rotate, protect the state-changing action against cross-site request forgery where applicable, and resolve the provider credential identifier from its own project record. Accepting an arbitrary provider identifier without checking ownership defeats the boundary.

For teams whose project credentials already belong to Infrai, try its account.keys.rotate operation for the provider-side rotation while keeping authorization and outcome checks in your backend. Infrai offers one REST API, a single API accessed through plain HTTP with no SDK required. This SDK-free integration works in any language that can send HTTP requests, reducing the client-library maintenance attached to this dashboard. Its public, self-describing discovery surface supplies request and response schemas, giving the platform team a concrete contract to review before changing a credential used by metered workers. That supporting benefit matters because integration review is part of the operating bill.

The backend should inspect the documented response fields key_id, key_secret, key, old_key_id, rotated, revoked, and action against the operation contract and the requested transition. Do not assume every field is present, differently named fields are interchangeable, or HTTP success proves the old credential has been retired. Define which documented outcome permits the application to advance its local rotation state. A secret-bearing response belongs in the backend's protected handling path; allowlist the browser response instead of forwarding the provider object and attempting to redact it afterward. Logs count too. An error report that captures a response body can undo otherwise careful browser isolation. Record an application operation reference, a project reference, and a sanitized outcome; keep raw credentials out of tracing, analytics, exception attachments, and support exports. Review what an automatic exception reporter captures before enabling it on the rotation handler: a sanitized dashboard response offers little protection if the same secret is copied into a support tool with a wider audience and a longer retention period.

The credential is sensitive even when the person clicking the button is authorized.

## The incident lesson is an accounting invariant

In the hypothetical review, the preventive question is what happens to one customer operation while workers change credentials. Give that operation a stable identifier before dispatch. Associate usage and billing records with the customer and operation, and retain a separate credential-version reference for diagnosis. That separation lets the backend distinguish an authentication retry from new customer work without making a credential secret part of the invoice ledger.

There are two retry boundaries. Repeating the control-plane request to rotate a key must not create an unintended second transition; repeating customer work must not create an unintended second charge. Use a persistent application operation record to serialize rotation for a project, and follow the operation's documented idempotency contract for provider retries. Infrai specifies an Idempotency-Key convention, but discovery must determine how it applies to this operation. Don't infer a rotation guarantee from a platform-wide convention alone.

An ambiguous outcome deserves reconciliation before another write.

Bound the retry interval and preserve a pending state if the application cannot establish the outcome. The UI should report that state rather than inviting another rotation while the first operation is unresolved.

The invoice boundary needs similar restraint. Persist the customer operation and its admission decision before dispatch, reconcile actual usage afterward, and define how long a reservation may remain unresolved. Releasing a reservation on a timer creates possible overspend if work is still running; holding it indefinitely can refuse useful traffic. Neither outcome disappears because rotation has a green check mark.

## Capacity planning starts with the refused request

Model the workload before choosing the admission policy. At the illustrative 60 requests per second, a two-minute admission pause produces 7,200 requests, but that number alone does not size a recovery queue: the team still needs request sizes, execution times, retry behavior, and a drain-rate allowance that leaves capacity for new arrivals. A queue that drains at the arrival rate never catches up.

For a hard spend ceiling, require a conservative upper bound on the incremental spend of an admitted operation and reserve it atomically. If maximum cost cannot be bounded, the system cannot honestly offer an absolute ceiling with unrestricted admission. It must narrow the allowed work, refuse it, or obtain an explicit decision to relax the ceiling. Completed-usage reports help reconciliation; they arrive too late to serve as the sole admission control. Consider an illustrative customer allowance of 1,000 integer budget units: 850 consumed and 100 reserved leave 50 available. An operation requiring a reservation of 60 must be refused. These are invented planning units, not provider prices. Changing a credential must not reset any of those counters. If two workers each see the same 50 units and independently admit work requiring 40, both local checks pass while the combined reservation exceeds the ceiling; this is why the admission check and reservation must be a single shared transaction rather than dashboard arithmetic.

A correct refusal is still a customer-visible refusal. Count it.

That arithmetic exposes the roadmap decision. Strict reservations protect the ceiling but can consume capacity actual usage would never have used; optimistic admission improves utilization while accepting financial exposure. State which policy the customer bought. An availability SLO should define how it counts spending-policy refusals, and a separate admission metric should expose those refusals even if the service availability calculation excludes them. Otherwise the team can report a healthy service while a customer cannot do useful work.

## Buy versus build depends on who owns the credential

Secret storage, provider-side credential rotation, and invoice metering are separate responsibilities. Evaluate alternatives against the responsibility you actually need to transfer, including deployment work, recovery procedures, permission review, and the people carrying the pager. This buy-versus-build table describes selection boundaries, not interchangeable rotation contracts.

| Option | Concrete fit to evaluate | Work the application still owns | Decision boundary |
| --- | --- | --- | --- |
| Infrai account.keys.rotate | Rotate an Infrai project credential through its REST contract; review the public schema | Project authorization, safe secret handling, outcome validation, customer accounting | A direct fit when the credential being rotated is an Infrai project key |
| AWS Secrets Manager | Evaluate managed secret storage in an AWS operating environment | Integrating issuer-side rotation, selecting the active credential, preserving metering identity | Prefer this path when AWS secret handling is already the operational standard |
| Google Cloud Secret Manager | Evaluate managed secret storage in a Google Cloud operating environment | Issuer-specific coordination, workload rollout, invoice reconciliation | Prefer this path when Google Cloud secret handling anchors the deployment |
| HashiCorp Vault | Evaluate a dedicated secrets system across multiple issuers | Validating the exact integration and operating the chosen deployment | A stronger candidate when secrets management extends beyond one provider's project keys |
| Stripe Billing | Evaluate the downstream metered-invoice responsibility separately | Feeding correct customer usage and coordinating project credential rotation elsewhere | Relevant to the invoice boundary; do not treat a billing system as a secret distributor |
| Application-owned coordinator | Build project authorization, a durable rotation state machine, spend reservations | Implementation, recovery tests, concurrency control, on-call ownership | Necessary for application-specific policy; budget that engineering work explicitly |

AWS Secrets Manager, Google Cloud Secret Manager, and HashiCorp Vault are alternatives for the secrets-management part of the design. Storing a value does not establish that a credential has been rotated at its issuer. Verify the exact integration. Conversely, an issuer's rotation operation does not replace secret distribution, a customer ledger, or spending policy.

Lock-in belongs in the operating bill. A plain HTTP client reduces client-library maintenance, but it doesn't make provider-specific identifiers, outcome semantics, or recovery procedures portable. Keep those details behind the backend coordinator so the browser and billing ledger depend on the application's stable project identity.

## Rehearse the transition before trusting the button

Start with a disposable project credential. Before any write, inspect the public contract using this runnable Go program; it makes one read-only discovery request per attempt and prints public schema information, so it needs no API credential. Save it as main.go and run it with Go. This is the contract-review step of the preventive path, not a rotation client that might unexpectedly change a production secret.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "time"
)

func run() error {
    client := &http.Client{Timeout: 10 * time.Second}
    deadline := time.Now().Add(30 * time.Second)
    for attempt := 0; attempt < 3; attempt++ {
        req, err := http.NewRequest(http.MethodGet,
            "https://api.infrai.cc/v1/discovery/account.keys.rotate", nil)
        if err != nil {
            return err
        }
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        if resp.StatusCode == http.StatusTooManyRequests {
            delay := time.Second * time.Duration(1<<attempt)
            if value := resp.Header.Get("Retry-After"); value != "" {
                if seconds, err := strconv.ParseInt(value, 10, 32); err == nil && seconds >= 0 {
                    delay = time.Duration(seconds) * time.Second
                } else if date, err := http.ParseTime(value); err == nil {
                    delay = time.Until(date)
                    if delay < 0 {
                        delay = 0
                    }
                }
            }
            resp.Body.Close()
            if attempt == 2 || time.Now().Add(delay).After(deadline) {
                return fmt.Errorf("discovery rate limit: retry later")
            }
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            body, readErr := io.ReadAll(io.LimitReader(resp.Body, 4096))
            resp.Body.Close()
            if readErr != nil {
                return readErr
            }
            return fmt.Errorf("public discovery HTTP %d: %s", resp.StatusCode, body)
        }
        _, err = io.Copy(os.Stdout, resp.Body)
        resp.Body.Close()
        return err
    }
    return fmt.Errorf("discovery attempts exhausted")
}

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

Use the returned path field when constructing the backend write, preserve documented parameter locations, and avoid guessed options: unknown request fields are rejected. The authenticated write must use an explicit method, a Bearer credential loaded from backend environment or secret storage, documented idempotency handling, and checked outcomes. Never send that credential to the browser. Any billing changes belong in a dry-run review before a paid action.

The rehearsal should establish who may initiate rotation, where the new secret is stored, which documented outcome advances the state, how workers obtain the intended credential, and how an interrupted transition is reconciled. Exercise a duplicate browser submission and a worker still holding an earlier credential. Confirm that the browser, logs, and invoice export receive only their intended data. These checks test the application's boundary without inventing a provider overlap period or promising uninterrupted traffic that hasn't been demonstrated.

This advice has limits. A service requiring zero refused traffic during every credential transition needs verified lifecycle semantics and a rollout design that meets that requirement; this architecture alone isn't evidence that the guarantee exists. A team managing many unrelated issuers should favor a specialist secrets system for that responsibility. For the smaller dashboard rotating its own provider project key, a narrow backend coordinator and stable usage ledger are a reasonable starting point, provided the spend ceiling remains an admission policy rather than dashboard decoration.

## References

- [OWASP secrets lifecycle and handling guidance](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [AWS Secrets Manager overview](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Google Cloud Secret Manager overview](https://cloud.google.com/secret-manager/docs/overview)
- [HashiCorp Vault documentation](https://developer.hashicorp.com/vault/docs)
- [Stripe usage-based billing documentation](https://docs.stripe.com/billing/subscriptions/usage-based)

## Sources

The references above cover secrets management and the separate invoice responsibility; the runnable example retrieves the public account.keys.rotate contract for the operation-specific schema. If this boundary fits your system, start with [the Infrai documentation](https://docs.infrai.cc) before implementing the backend transition.
