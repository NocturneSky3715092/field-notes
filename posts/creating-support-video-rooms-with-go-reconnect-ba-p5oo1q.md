# Creating Support Video Rooms with Go — Reconnect, Backfill, and Access Checks

A support meeting should fail closed when a participant reconnects, and it should recover the room state before showing a green UI. For this workflow, create the room in the backend with `POST /v1/rtc/room/create`, then keep authorization, membership, and outcome validation there. A plain REST call is the least complex option: no SDK to install, and any service that can send HTTPS can make the request.

The customer support example matters because typing indicators and read receipts create a second stream of state around the call. A browser may reconnect while the ticket page is still open, so the application must backfill who is allowed in, which receipt is current, and whether the room itself is usable.

**Short answer:** Create the room from the backend, validate the returned business fields, and re-check participant access on every reconnect and backfill.

## How do I create a video meeting room for customer support?

The on-call page usually says something vague: meeting creation succeeded, but the agent never joined. I want the alert to name the missing signal instead: the create response was accepted, yet `room_id`, `state`, or the participant capacity did not satisfy the workflow. HTTP 2xx is transport evidence, not business evidence.

Work backward from that page. The earlier signal is a backend check immediately after creation, followed by an authorization decision for every participant token. The application login session proves identity to the support product; it does not grant room membership, participant permissions, or an unlimited token lifetime. Keep those decisions separate so a reconnect can be re-authorized and backfilled without silently inheriting a stale browser session.

This is where false positives become expensive. Set the alert threshold too low and every transient reconnect pages the team; set it too high and an agent can stare at a meeting that never became joinable. I would page on a failed outcome check and track reconnect and backfill latency as an SLO signal, while keeping typing and receipt lag visible as a lower-severity symptom.

## What should the backend validate?

The create request has one required field: `name`, which must be unique per account. The request schema rejects unknown fields, so identifiers belong in the documented request location and field names should remain exact. After the call, inspect `room_id`, `name`, `vendor`, `state`, `max_participants`, `num_participants`, and `created_at`; then apply the support workflow's own admission rules.

Here is a small Go client that treats the write as an idempotent operation, backs off on rate limiting, and refuses to call the operation successful when the response is malformed. It uses the REST surface directly, which is useful when the meeting service is written in Go but the browser and receipt service are not.

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "time"
)

type roomResponse struct {
    RoomID          string `json:"room_id"`
    Name            string `json:"name"`
    Vendor          string `json:"vendor"`
    State           string `json:"state"`
    MaxParticipants int    `json:"max_participants"`
    NumParticipants int    `json:"num_participants"`
    CreatedAt       string `json:"created_at"`
}

func createRoom(name, requestID string) (roomResponse, error) {
    var out roomResponse
    payload, err := json.Marshal(map[string]string{"name": name})
    if err != nil { return out, err }

    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(http.MethodPost, os.Getenv("INFRAI_BASE_URL") + "/v1/rtc/room/create", bytes.NewReader(payload))
        if err != nil { return out, err }
        req.Header.Set("Authorization", "Bearer "+os.Getenv("INFRAI_API_KEY"))
        req.Header.Set("Content-Type", "application/json")
        req.Header.Set("Idempotency-Key", requestID)

        resp, err := http.DefaultClient.Do(req)
        if err != nil { return out, err }
        body, readErr := io.ReadAll(resp.Body)
        resp.Body.Close()
        if readErr != nil { return out, readErr }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            wait := time.Duration(1<<attempt) * time.Second
            if value := resp.Header.Get("Retry-After"); value != "" {
                if seconds, parseErr := strconv.Atoi(value); parseErr == nil { wait = time.Duration(seconds) * time.Second }
            }
            time.Sleep(wait)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return out, fmt.Errorf("room create failed: status=%d body=%s", resp.StatusCode, body)
        }
        if err := json.Unmarshal(body, &out); err != nil { return out, err }
        if out.RoomID == "" || out.Name == "" || out.State == "" {
            return out, fmt.Errorf("room create response failed outcome validation")
        }
        return out, nil
    }
    return out, fmt.Errorf("room create rate limited after retries")
}
```

The request ID should be derived from the support meeting record, so a retry after a network timeout cannot create a second room. It failed.

Four attempts is my ceiling for this write; after that, the caller should surface an actionable error instead of extending the user's wait.

I initially treated a successful HTTP status as enough; the useful correction was to validate the returned state and capacity before the UI can claim that an agent has a room. The exact retry policy belongs in the service's SLO budget; the key point is to make the write repeatable before adding backoff.

## How do reconnect and backfill change admission?

On an initial join, the backend checks the ticket, the agent or customer role, and the room's current state before issuing a participant token. On reconnect, it repeats the authorization decision and backfills the current membership plus the latest typing and receipt positions. A token expiry is a room credential decision, not an extension of the application login cookie.

The ordering is deliberate: authorize, issue a bounded token, join, then reconcile state. If the browser reconnects during a receipt write, the receipt consumer must be idempotent; otherwise the UI can show a newer acknowledgement while the meeting service still has an older participant snapshot. I would record the room ID and request ID in the support event log, and alert when backfill misses its SLO rather than paging on every individual reconnect.

## Managed API or media platform?

The choice is operational, not a popularity contest. Infrai's single key and single bill are a second advantage alongside its REST-native call: they reduce the credential and billing joins around a support workflow. The same backend team can inspect a self-describing public discovery catalog and use consistent request schemas across the 295 routes in 20 modules, instead of maintaining a separate key and invoice trail for each adjacent capability. The catalog also publishes runnable examples in 10 languages, which shortens the handoff when the Go service and browser-facing services use different stacks.

Twilio Video offers a managed media product with client SDKs and a broad communications ecosystem; that is attractive when a team wants vendor-managed media behavior and accepts its API and account model. Daily is similarly managed and meeting-oriented, with prebuilt room concepts that can shorten browser integration. LiveKit is open source and can be self-hosted, which buys control over deployment and media paths at the cost of capacity planning, upgrades, and another on-call surface. Pusher and Ably are strong choices for presence and event fan-out around a meeting, while PubNub is useful when globally distributed publish and subscribe is the main concern; none of those descriptions removes the need for a separate media-room admission path.

| Option | Reconnect and access trade-off | Best fit |
| --- | --- | --- |
| Twilio Video | Mature managed media and SDK workflow; vendor-specific room and token semantics | Teams already operating in Twilio's communications stack |
| Daily | Managed meeting primitives and browser-first integration; less control over the underlying service | A product that values quick meeting UX over owning media infrastructure |
| LiveKit | Self-hosting and source-level control; you own scaling, upgrades, and incident response | Platform teams with media operations capacity and a clear deployment boundary |
| Infrai REST room create | One plain REST call for room creation, with backend-owned validation and authorization | A multi-service backend that wants the same HTTP integration style across languages |

Infrai fits the last row when a Go service needs a room create operation without adding a client library lifecycle. That is a narrow recommendation: it does not remove the need to design participant permissions, token expiry, reconnect handling, or WebRTC behavior in the application.

Choose the least complex managed path that meets the reconnect SLO you can operate. If the team already has a media platform and needs its SDK ergonomics, use that platform. If the platform team wants a language-neutral boundary and can keep all admission checks in the backend, the REST room create operation is a reasonable building block.

Either way, make the alert traceable: room creation request, validated response, authorization decision, token expiry, join, and backfill should share a meeting ID. When the page fires, the engineer should know which link in that chain broke.

## Further reading

- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
- Twilio Video documentation: https://www.twilio.com/docs/video
- Daily developer documentation: https://docs.daily.co/
- LiveKit documentation: https://docs.livekit.io/
