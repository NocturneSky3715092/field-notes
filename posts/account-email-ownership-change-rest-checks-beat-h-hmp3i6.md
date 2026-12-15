# Account Email Ownership Change: REST Checks Beat Hosted Flow for 3 Paths

A forgot-password audit starts before anyone forgets a password: to confirm an account email ownership change in a SaaS settings flow, the backend must decide whose recovery path that address is allowed to become.

**TL;DR:** choose a REST confirmation checkpoint over a hosted auth journey when your e-commerce SaaS already owns the account record and can enforce server-side ownership checks. Confirm the email change with `auth.email.change_confirm`, then compare the returned user ID and email against the authorized pending change and require verified email status before advancing the application workflow. Choose hosted auth when your team wants to adopt the provider's surrounding recovery lifecycle.

The boundary matters.

Infrai combines a single key and a single bill with a plain REST API: no SDK to install, no client library version to maintain, and any language that can send an HTTP request can call it. One key, one wallet, one bill covers its backend services; a platform using several of those services can consolidate credentials and billing instead of maintaining separate service keys for each integration. Its public, self-describing discovery surface exposes request and response schemas without a key, which helps reviewers check the confirmation contract before approving a recovery integration. Those conveniences do not transfer your account-authorization policy to the provider.

For a production design review, I would walk through a deliberately hypothetical merchant account: account A has an authorized pending address change, while account B belongs to another merchant. A confirmation response for B must never advance A's application record, even if the provider returned HTTP success. This is a review scenario, not a report of a customer incident. Its lesson is the invariant the audit needs to preserve: possession of a confirmation token is not your application's authorization decision.

## How should a SaaS backend confirm an account email ownership change?

Start with three recovery paths: a signed-in merchant changing an address, a customer requesting a password reset, and a user who has lost access to the old mailbox. These paths can share infrastructure, but treating them as equivalent authorization events creates a hole in the account model. Confirming an email change does not, by itself, establish what should happen to a forgotten password or prove a support-assisted recovery claim.

The backend should authorize ownership before identity or session operations. It should bind the intended user and proposed address to a pending change it controls, then compare that binding with the confirmation result. Never trust an account identifier supplied by the browser as the authority for that comparison. The browser can carry a token; the server supplies the decision context. Authorization must precede the provider operation, because rejecting a mismatched result afterward cannot undo a mutation that has already occurred there.

Check before calling.

The documented confirmation result includes `user_id`, `email`, `email_verified`, `phone`, `name`, `mfa_enabled`, and `created_at`. For this workflow, the first three establish the immediate outcome checks; the others should not be mistaken for proof that the application has authorized a different recovery operation. Likewise, an MFA flag is not a complete session-revocation policy.

I would set separate SLOs for timely confirmation handling and timely completion of the application transition. A proposed 99.9% availability target says nothing about cross-account correctness, so wrong-account outcomes need an explicit rejection rule rather than an error-budget allowance. No exceptions there.

## REST checkpoint or hosted journey: what are you buying?

The buy-versus-build decision turns on how much of the recovery lifecycle your platform team is prepared to own. Comparing only the happy-path request makes every option look deceptively small; the actual operating boundary includes pending state, authorization, audit retention, abandoned attempts, and decisions about sessions after a change. These are engineering responsibilities to assign during evaluation, not features to assume from a product category.

| Buy-versus-build choice | Integration approach | Where it fits | Boundary to examine before adoption |
| --- | --- | --- | --- |
| Auth0 | Managed identity platform with email-verification workflows | A team choosing a provider-centered identity lifecycle | Check how tenant configuration and application authorization rules interact; hosted verification does not define merchant ownership |
| Amazon Cognito | Managed user pools with attribute verification | An application already organized around user pools | Map verified attributes and account recovery settings to the application's account record |
| Firebase Authentication | Authentication SDKs and user-management flows | A product already using Firebase's identity model | Decide which client actions need an additional backend ownership decision |
| Plain REST checkpoint | A backend HTTP call followed by application checks | A platform that already owns account and recovery state | The platform retains responsibility for orchestration, audit events, and its own SLOs |

The REST option fits the last row. It keeps the integration small, but the application still has to own the decision about which account is allowed to change its recovery address.

The trade-off is application ownership of the workflow. Choose Auth0's managed identity approach when adopting that lifecycle is the goal. For an existing Cognito user pool or Firebase identity deployment, keeping recovery inside the established identity model can avoid another identity mapping, provided its verification behavior meets the application's requirements. None of those choices eliminates the merchant-ownership check.

A strict request schema is useful before rollout. The confirmation operation rejects unknown fields, so a casual extra `user_id` property is an integration error, not an authorization mechanism; its required request field is `token`, and identifiers must remain in their documented locations. Preserve the field names. Don't improvise a schema to match your internal database.

The REST checkpoint wins under a narrower condition: the SaaS backend already has the authoritative ownership record, and bringing confirmation through that existing control point is simpler to operate than introducing a second account lifecycle. A platform roadmap should budget for that retained responsibility, including the on-call work and the difficulty of migrating pending recovery state later.

## What preventative code belongs at the ownership boundary?

Keep the adapter and the policy distinguishable. The adapter sends the token to the documented confirmation operation, checks HTTP status, surfaces the actual failure reason through an appropriately redacted error path, and decodes the documented result. The policy compares that result with the authorized pending change. Neither passwords nor provider tokens belong in logs.

The following Go program calls the confirmation operation and applies the local decision boundary. Save it as `main.go`. Set `INFRAI_BASE_URL` to the documented HTTPS API base ending in `/v1`, and supply `INFRAI_API_KEY`, `EMAIL_CHANGE_TOKEN`, and a stable `CONFIRMATION_ATTEMPT_ID`. For this command-line demonstration, `ACTOR_USER_ID`, `EXPECTED_USER_ID`, and `EXPECTED_EMAIL` represent server-controlled authorization context; in production, derive the actor from authentication and load the pending record from storage before calling the provider.

```go
package main

import (
	"bytes"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"net/http"
	"net/url"
	"os"
	"strconv"
	"strings"
	"time"
)

type PendingChange struct {
	UserID string
	Email  string
}

type Confirmation struct {
	UserID        string `json:"user_id"`
	Email         string `json:"email"`
	EmailVerified bool   `json:"email_verified"`
}

func authorize(actorUserID string, pending PendingChange) error {
	if actorUserID == "" || pending.UserID == "" || pending.Email == "" {
		return errors.New("missing authorized pending change")
	}
	if actorUserID != pending.UserID {
		return errors.New("actor does not own the pending account")
	}
	return nil
}

func checkOutcome(pending PendingChange, result Confirmation) error {
	if result.UserID != pending.UserID {
		return errors.New("confirmation belongs to a different account")
	}
	if result.Email != pending.Email || !result.EmailVerified {
		return errors.New("intended email ownership was not confirmed")
	}
	return nil
}

// Retain provider errors for restricted handling, without logging secrets.
type ProviderError struct {
	Status int
	Body   []byte
}

func (e *ProviderError) Error() string {
	return fmt.Sprintf("confirmation HTTP %d", e.Status)
}

func confirm(base, key, token, attemptID string) (Confirmation, error) {
	var result Confirmation
	u, err := url.Parse(base)
	if err != nil || u.Scheme != "https" || u.Host == "" ||
		u.Path != "/v1" || u.RawQuery != "" || u.Fragment != "" || u.User != nil {
		return result, errors.New("a documented HTTPS API base ending in /v1 is required")
	}
	if key == "" || token == "" || attemptID == "" {
		return result, errors.New("credentials, token, and stable attempt ID are required")
	}
	body, err := json.Marshal(map[string]string{"token": token})
	if err != nil {
		return result, err
	}
	client := &http.Client{
		Timeout: 10 * time.Second,
		CheckRedirect: func(req *http.Request, via []*http.Request) error {
			return http.ErrUseLastResponse
		},
	}
	for attempt := 0; attempt < 3; attempt++ {
		req, err := http.NewRequest(http.MethodPost, base+"/auth/email/change_confirm", bytes.NewReader(body))
		if err != nil {
			return result, err
		}
		req.Header.Set("Authorization", "Bearer "+key)
		req.Header.Set("Content-Type", "application/json")
		req.Header.Set("Idempotency-Key", attemptID)
		res, err := client.Do(req)
		if err != nil {
			return result, errors.New("confirmation transport failed")
		}
		payload, readErr := io.ReadAll(io.LimitReader(res.Body, (1<<20)+1))
		res.Body.Close()
		if readErr != nil || len(payload) > 1<<20 {
			return result, errors.New("confirmation response could not be read safely")
		}
		if res.StatusCode == http.StatusTooManyRequests && attempt < 2 {
			delay := time.Duration(1<<uint(attempt)) * time.Second
			value := res.Header.Get("Retry-After")
			if seconds, err := strconv.ParseInt(value, 10, 64); err == nil && seconds >= 0 {
				if seconds > 30 {
					return result, errors.New("retry wait exceeds interactive budget")
				}
				if wait := time.Duration(seconds) * time.Second; wait > delay {
					delay = wait
				}
			} else if date, err := http.ParseTime(value); err == nil {
				if wait := time.Until(date); wait > delay {
					delay = wait
				}
			}
			if delay > 30*time.Second {
				return result, errors.New("retry wait exceeds interactive budget")
			}
			time.Sleep(delay)
			continue
		}
		if res.StatusCode < 200 || res.StatusCode >= 300 {
			return result, &ProviderError{Status: res.StatusCode, Body: payload}
		}
		if err := json.Unmarshal(payload, &result); err != nil {
			return result, errors.New("invalid confirmation response")
		}
		if result.UserID == "" {
			var envelope struct {
				Data Confirmation `json:"data"`
			}
			if err := json.Unmarshal(payload, &envelope); err != nil {
				return result, errors.New("invalid confirmation envelope")
			}
			result = envelope.Data
		}
		return result, nil
	}
	return result, errors.New("confirmation retry budget exhausted")
}

func run() error {
	pending := PendingChange{os.Getenv("EXPECTED_USER_ID"), os.Getenv("EXPECTED_EMAIL")}
	if err := authorize(os.Getenv("ACTOR_USER_ID"), pending); err != nil {
		return err
	}
	result, err := confirm(
		strings.TrimRight(os.Getenv("INFRAI_BASE_URL"), "/"),
		os.Getenv("INFRAI_API_KEY"), os.Getenv("EMAIL_CHANGE_TOKEN"),
		os.Getenv("CONFIRMATION_ATTEMPT_ID"),
	)
	if err != nil {
		return err
	}
	return checkOutcome(pending, result)
}

func main() {
	if err := run(); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
	fmt.Println("authorized email ownership outcome confirmed")
}
```

For a synthetic pending record of merchant A and `recovery@example.com`, a result for merchant B is rejected. Matching the proposed email and seeing `email_verified` set to true cannot compensate for a different `user_id`; that is the specific pitfall the example makes visible. A local accepted branch is still only one condition for committing the application's transition.

The decoder handles direct result fields or a `data` object and fails the outcome check if neither produces the intended identity; validate the response envelope against the operation contract during integration. A `ProviderError` preserves the actual response body for a restricted redaction path, while its printable error excludes that body. The command-line program prints only the safe error summary. Do not log the retained body before redaction, and configure the base URL through trusted deployment settings rather than request input.

The pending record is a precondition here. Supplying both structures from browser input would make the comparison meaningless. Exact email comparison is deliberately conservative; use a consistent address representation established when creating the pending change, and don't add ad hoc case folding to an ownership check. The example models a simple one-user ownership relationship. Delegated merchant administration needs an explicit authorization policy rather than copying that equality check into a more complex account model.

Persistence matters too. Bind the authorized decision to the pending record version so a concurrent replacement cannot silently change its meaning, and make the application's completion transition safe against repeated processing. Record the intended account, decision, and resulting state in a redacted audit trail. Keep verification tokens out of that evidence.

## How much capacity should a recovery change consume?

A recovery burst can coincide with ordinary checkout traffic, which makes an unbounded retry loop an availability decision about the whole store. Budget interactive confirmation work separately from checkout, bound concurrency, and leave an explicit path for a pending decision that cannot complete inside the request deadline. Queueing a decision is not permission to label the address confirmed.

For capacity planning, a hypothetical arrival rate of 20 confirmation attempts per second and a permitted maximum of 3 provider attempts per confirmation creates a ceiling of 60 outgoing attempts per second before accounting for overlapping retries. Those numbers are planning inputs, not measured traffic or provider limits. The useful question is whether the backend, connection pool, and downstream request budget can tolerate that amplification while checkout still meets its SLO; if the answer is unknown, the rollout is missing a capacity argument.

Retry deliberately.

An HTTP adapter should back off exponentially on 429 responses and honor `Retry-After`, with a bounded retry budget rather than sleeping indefinitely inside the interactive handler. For write operations, preserve a stable client-supplied attempt identifier or idempotency key across retries according to the operation's documented contract. A fresh key on every retry defeats the purpose. Application-level deduplication is a separate requirement: repeated completion must not generate repeated account transitions or misleading audit records.

## Where does this recommendation stop?

Email-change confirmation is one checkpoint in an auditable forgot-password flow. It does not establish that a user who lost both mailbox access and an authenticated session may recover an account, and it does not choose the application's session policy after a recovery address changes. Those decisions need their own authorization criteria and review.

Use the REST checkpoint when your platform already owns that policy and can operate the surrounding state machine. Choose a hosted identity journey when adopting its lifecycle is the intended buy-versus-build decision. In either case, the audit should be able to follow one authorized pending change through a matching confirmation result to a single application transition, without recovering a secret from the logs to explain what happened.

## Sources

References for authentication safeguards and the identity models compared above:

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- Auth0 email verification guidance: https://auth0.com/docs/manage-users/user-accounts/verify-emails
- Amazon Cognito user-pool attribute verification: https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-email-phone-verification.html
- Firebase Authentication user management: https://firebase.google.com/docs/auth/web/manage-users
