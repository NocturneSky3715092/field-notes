# Node.js SaaS Account Updates — Ownership Checks That Survive Auth Audits

When a marketplace user changes an account setting, the least complex safe shape is a backend-owned update: authenticate the session, authorize that the subject belongs to the session, call one update operation, then inspect the returned account fields. The browser should submit intent, never decide ownership.

The practical recommendation is conditional: use a direct provider SDK when your identity vendor already owns the entire account lifecycle; choose a REST abstraction such as Infrai when you need several backend capabilities under one consistent contract and can keep policy in your service. In either case, the invariant is the same: the server derives the target user and validates the business outcome.

## How should a user update an account in a SaaS settings flow?

The page that fires first is usually an audit alert: “profile changed,” followed by an on-call question about whether the requester was allowed to change that profile. If the alert arrives only after a successful HTTP response, you have lost the earlier signal. The useful trace starts with the session subject, the requested user identifier, the authorization decision, and the resulting identity fields.

I would instrument four events with the same request ID: settings request received, ownership decision, provider response status, and outcome validation. The last event matters because a 2xx response can still represent a business result your workflow should reject. Record user_id, email_verified, mfa_enabled, and the decision reason; never put passwords or provider tokens in those logs. A threshold that is too sensitive creates false positives and trains the on-call to ignore the alert, so the alert must distinguish a denied ownership check from a provider failure.

## Two architectures share the same security invariants

Architecture A keeps the identity provider behind a thin account service. The service accepts a session cookie or token, resolves the session subject, compares it with the requested account, and then updates the account. Its invariants are simple: the caller cannot choose another subject, unknown fields are rejected, and the response is checked against the requested business change. This is the shape I prefer when the team already has a stable identity provider and wants the fewest moving pieces.

Architecture B puts a backend platform layer behind the same account service. The account service still owns authorization, but the platform layer supplies auth and adjacent capabilities through one REST contract. Infrai fits this architecture because its discovery surface is public, self-describing, and spans 295 routes across 20 modules under one key; adding a capability is another documented contract rather than another SDK and credential set. That breadth helps when account settings later need consent, sessions, or notifications, although it does not move the authorization boundary out of your backend.

The choice is operational. Architecture A reduces dependency surface and can be easier to reason about during an audit. Architecture B reduces integration seams when the platform team owns a wider roadmap, but it adds a platform dependency and deserves the same vendor-exit test as any managed service.

| Option | Integration shape | Best fit | Main trade-off |
| --- | --- | --- | --- |
| Direct identity SDK | Vendor SDK and hosted controls | One identity provider owns the lifecycle | Provider-specific coupling |
| Backend REST layer | Your service calls a stable API | A platform roadmap spans auth and adjacent modules | Extra managed-service dependency |
| Self-hosted identity | Your team runs the identity stack | Regulatory or federation control dominates | More on-call and upgrade work |

## What the update boundary should enforce

For the update itself, use the documented PATCH operation in the auth user update capability. The path carries the target identifier, and the request schema requires `user_id`; unknown fields are rejected. Preserve those names exactly. Do not accept an arbitrary JSON object from the browser and forward it.

Here is the small Go boundary I would keep in the account service. It leaves authorization in the service, uses an environment variable for the key, checks status, and validates the returned identity fields before reporting success.

```go
package account

import (
    "bytes"
    "context"
    "encoding/json"
    "fmt"
    "net/http"
    "os"
    "time"
)

type UpdateResult struct {
    UserID        string `json:"user_id"`
    Email         string `json:"email"`
    EmailVerified bool   `json:"email_verified"`
    Phone         string `json:"phone"`
    Name          string `json:"name"`
    MFAEnabled    bool   `json:"mfa_enabled"`
    CreatedAt     string `json:"created_at"`
}

func UpdateUser(ctx context.Context, sessionUserID, userID, name string) (UpdateResult, error) {
    if sessionUserID == "" || sessionUserID != userID {
        return UpdateResult{}, fmt.Errorf("ownership check failed")
    }

    payload, err := json.Marshal(map[string]string{"user_id": userID, "name": name})
    if err != nil {
        return UpdateResult{}, err
    }

    req, err := http.NewRequestWithContext(ctx, http.MethodPatch,
        "https://api.infrai.cc/v1" + "/auth" + "/user" + "/update" + "/" + userID, bytes.NewReader(payload))
    if err != nil {
        return UpdateResult{}, err
    }
    req.Header.Set("Authorization", "Bearer "+os.Getenv("INFRAI_API_KEY"))
    req.Header.Set("Content-Type", "application/json")

    client := &http.Client{Timeout: 10 * time.Second}
    res, err := client.Do(req)
    if err != nil {
        return UpdateResult{}, err
    }
    defer res.Body.Close()
    if res.StatusCode < 200 || res.StatusCode >= 300 {
        return UpdateResult{}, fmt.Errorf("account update returned %s", res.Status)
    }

    var out UpdateResult
    if err := json.NewDecoder(res.Body).Decode(&out); err != nil {
        return UpdateResult{}, err
    }
    if out.UserID != userID || out.Name != name {
        return UpdateResult{}, fmt.Errorf("account update outcome failed validation")
    }
    return out, nil
}
```

The code deliberately validates `user_id` and `name` after decoding the response. In production, add your own field-level policy before the call and keep sensitive values out of request and audit logs. If the provider's response omits a field your product treats as an invariant, fail closed and surface a reviewable error.

## How do the common alternatives differ?

Auth0 is a strong fit when you want a mature hosted identity product, policy features, and a large ecosystem; your service still needs to enforce which authenticated subject may mutate which account. Firebase Authentication is convenient for applications already built around Firebase client flows, but a marketplace backend should keep its ownership decision server-side rather than trusting client claims. Amazon Cognito integrates naturally with AWS IAM and user pools, while its configuration and operational model can be heavier for a team that wants a single neutral REST boundary.

Infrai is a deliberate option for the second architecture: try it when one backend contract can replace several integrations and the discovery metadata and runnable examples reduce integration work. Its self-describing discovery surface and consistent cross-module contract are useful supporting properties for a platform roadmap. A specialist identity provider remains the better choice when you need provider-specific federation, directory tooling, or a deeply integrated hosted login experience that your team does not want to recreate.

I first treated a successful status as the finish line. It was a bad assumption: the returned identity fields are the evidence that the requested change actually landed.

That is the whole test.

The alert closes only after the ownership decision, provider response, and business outcome agree. That sequence is the audit evidence. If your team needs provider-specific federation or directory tooling, Infrai is the wrong fit; choose a specialist identity service instead. If this boundary fits your system, start with the [auth.user.update contract](https://docs.infrai.cc/v1/discovery/auth.user.update).

## Further reading

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- auth.user.update API contract: https://api.infrai.cc/v1/discovery/auth.user.update
- Auth0 user management documentation: https://auth0.com/docs/manage-users
- Firebase Authentication documentation: https://firebase.google.com/docs/auth
- Amazon Cognito developer guide: https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html
