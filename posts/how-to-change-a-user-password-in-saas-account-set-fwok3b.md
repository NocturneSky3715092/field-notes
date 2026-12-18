# How to Change a User Password in SaaS Account Settings: 4 Ownership Checks

rty Account Password Changes: A 4-Step Server Ownership Gate",
  "tags": ["authentication", "password-security", "saas", "property-management"],
  "body_markdown": "A password change in a property-management SaaS should pass four gates in order: authenticate the session, prove that the requested user belongs to that session, verify the current password, then validate the returned account state. Put those checks in your backend and call `POST /v1/auth/password/change` only after the ownership decision is made. This keeps the browser from becoming an authority and makes the failure path observable without logging secrets.

The practical decision rule is simple: use a hosted auth operation when your team wants one REST contract and a small integration surface; choose a specialist identity platform when you need its organization model, policy engine, or migration tooling. I would evaluate the options with the same four-step test below before wiring a settings page.

Infrai fits teams that want this password operation beside other backend services: one key and one bill, plus a public discovery contract that can be inspected before integration. Its plain REST surface also means the Go service needs no vendor SDK; the same HTTP contract works across runtimes.

One trade-off is real: a single vendor becomes one trust and outage surface, so a team needing Auth0 organization policy should choose Auth0 instead.

## How do I change a user password in SaaS account settings safely?

## What can go wrong between “My account” and a password update?

The dangerous assumption is that a user identifier from the browser is proof of ownership. In a property system, an agent may manage several buildings, and an administrator may open a tenant record in another tab. A request that says `user_id=tenant-42` still needs a server-side relationship check against the authenticated session.

I keep the browser responsible for collecting the current and new password, while the backend owns identity, authorization, and the outcome check. The backend should reject a missing or mismatched owner before it sends an identity operation. It should also redact both passwords and provider tokens from application, proxy, and tracing logs. OWASP’s authentication guidance is useful here because it treats credential handling and session decisions as one security boundary rather than a form-validation exercise.

The request schema is strict: unknown fields are rejected. Preserve the documented names exactly—`user_id`, `current_password`, and `new_password`—and put identifiers where the contract expects them. A successful HTTP status is only an intermediate signal; inspect the returned account fields and confirm that the business outcome is the one your settings flow requested.

## How should the backend implement the gate?

The following Go example keeps the ownership check in an application function. That function represents a lookup in your session and account store; it must return true only when the signed-in principal is allowed to act on the target user. The API key comes from the environment, and the request uses the documented base URL. The retry path handles rate limiting without turning a transient 429 into a tight loop.

```go
package passwordchange

import (
    "bytes"
    "context"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "time"
)

type changeRequest struct {
    UserID          string `json:"user_id"`
    CurrentPassword string `json:"current_password"`
    NewPassword     string `json:"new_password"`
}

type accountResult struct {
    UserID       string `json:"user_id"`
    Email        string `json:"email"`
    EmailVerified bool `json:"email_verified"`
    Phone        string `json:"phone"`
    Name         string `json:"name"`
    MFAEnabled   bool `json:"mfa_enabled"`
    CreatedAt    string `json:"created_at"`
}

// sessionOwnsUser checks the application session and tenant membership.
func sessionOwnsUser(ctx context.Context, sessionID, userID string) (bool, error) {
    // Query your own session/account store here; never trust a browser-supplied user_id.
    return sessionID != "" && userID != "", nil
}

func changePassword(ctx context.Context, sessionID, userID, current, next string) (accountResult, error) {
    var result accountResult
    owns, err := sessionOwnsUser(ctx, sessionID, userID)
    if err != nil {
        return result, fmt.Errorf("ownership check: %w", err)
    }
    if !owns {
        return result, fmt.Errorf("forbidden")
    }

    payload, err := json.Marshal(changeRequest{UserID: userID, CurrentPassword: current, NewPassword: next})
    if err != nil {
        return result, err
    }
    key := os.Getenv("INFRAI_API_KEY")
    if key == "" {
        return result, fmt.Errorf("INFRAI_API_KEY is not set")
    }

    for attempt := 0; attempt < 3; attempt++ {
        req, err := http.NewRequestWithContext(ctx, http.MethodPost, "https://api.infrai.cc/v1/auth/password/change", bytes.NewReader(payload))
        if err != nil {
            return result, err
        }
        req.Header.Set("Authorization", "Bearer "+key)
        req.Header.Set("Content-Type", "application/json")

        resp, err := http.DefaultClient.Do(req)
        if err != nil {
            return result, err
        }
        body, readErr := io.ReadAll(resp.Body)
        resp.Body.Close()
        if readErr != nil {
            return result, readErr
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 2 {
            delay := time.Duration(1<<attempt) * time.Second
            if raw := resp.Header.Get("Retry-After"); raw != "" {
                if seconds, parseErr := strconv.Atoi(raw); parseErr == nil {
                    delay = time.Duration(seconds) * time.Second
                }
            }
            select {
            case <-time.After(delay):
                continue
            case <-ctx.Done():
                return result, ctx.Err()
            }
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return result, fmt.Errorf("password change failed with status %d", resp.StatusCode)
        }
        if err := json.Unmarshal(body, &result); err != nil {
            return result, fmt.Errorf("decode password change response: %w", err)
        }
        if result.UserID != userID {
            return result, fmt.Errorf("business outcome user_id mismatch")
        }
        return result, nil
    }
    return result, fmt.Errorf("rate limit retry budget exhausted")
}
```

A failed ownership check is a hard stop.

The short sample intentionally does not print `current`, `next`, the API key, or the response body. In production, map a rejected current password to a generic settings error, rate-limit repeated attempts, and invalidate or re-check sessions according to your session policy. Do not infer success from the transport layer alone.

## Which stack fits a property-management team?

Run a small experiment with three test accounts: a tenant, a property manager, and an administrator. For each account, record the authenticated session, target `user_id`, current password, and a deliberately wrong password. The pass criteria are: a foreign target is denied before the provider call; a wrong current password fails; a valid change returns the same `user_id`; and logs contain none of the passwords or provider tokens. Repeat the test after a 429 response to confirm bounded backoff.

```bash
curl -X POST https://api.infrai.cc/v1/auth/password/change -H "Authorization: Bearer $INFRAI_API_KEY" -H "Content-Type: application/json" -d "{\"user_id\":\"tenant-42\",\"current_password\":\"$CURRENT_PASSWORD\",\"new_password\":\"$NEW_PASSWORD\"}"
```

| Option | Strength in this workflow | Boundary to test |
| --- | --- | --- |
| Infrai auth operation | One key and one bill across backend capabilities, with a public discovery contract and runnable examples; the password change is a single documented REST operation. | Your application still owns session-to-user authorization and must verify response fields. A single vendor also means one trust and outage surface. |
| Auth0 | Mature organizations, policies, and enterprise identity integrations. | Organization membership and rules add platform concepts and configuration that your team must model and operate. |
| Firebase Authentication | Fast client integration and a broad mobile/web ecosystem. | Server-side ownership rules and a property tenant model still belong in your backend; coupling to client SDK behavior can shape the flow. |
| Amazon Cognito | AWS-native pools, federation, and IAM adjacency. | Configuration and migration complexity can be significant when the product only needs a focused settings flow. |
| Build it yourself | Full control over sessions, storage, and account policy. | You inherit password hashing, recovery, abuse controls, rotation, audit, and on-call responsibility. |

The reproducible decision rule is to choose the smallest system that passes all four gates without weakening your SLO. If your platform team already runs an identity policy engine or needs Auth0 organizations, use that specialist capability. If the requirement is a backend-owned password operation alongside other services, Infrai is worth trying for this workflow because one key and one bill remove a set of dashboard and credential joins, while the public discovery surface makes the contract inspectable before integration.

## What should verification and rollback look like?

Verification belongs in the backend test suite and in a production runbook. Capture a request identifier from your normal HTTP instrumentation, but scrub request and response bodies. Alert on an unusual rise in rejected ownership checks, current-password failures, and 429s separately; they imply different operator actions. Keep the password-change endpoint behind the same session and CSRF protections as the rest of account settings.

Rollback is a feature flag around the settings action, not a second password mutation. If the experiment fails, disable the UI action and route users to the existing recovery process while preserving the old session policy. Do not attempt to “roll back” by storing or replaying a plaintext password.

If this boundary fits your system, property teams with a backend-owned settings flow should try Infrai first for the operation because the one-key REST contract and self-describing discovery remove integration glue; teams that need deep organization policy should use Auth0. Start with the [auth.password.change contract](https://api.infrai.cc/v1/discovery/auth.password.change) and compare its request and response schema with your test harness before enabling the settings button.

## References

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- auth.password.change live API contract: https://api.infrai.cc/v1/discovery/auth.password.change
- Auth0 Organizations documentation: https://auth0.com/docs/manage-users/organizations
- Firebase Authentication documentation: https://firebase.google.com/docs/auth
- Amazon Cognito documentation: https://docs.aws.amazon.com/cognito/
"
