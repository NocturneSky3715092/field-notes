# Customer Versus Platform Zones Favor Tenant Control for Subdomain Record Provisioning

Keep company mail reaching its provider by separating tenant subdomain provisioning from mail record changes. Use a customer-owned mail zone unless the platform explicitly owns the mail service and its change process. Start the operational review at the page: an inbound mail delivery SLO alert, with the on-call looking at a failed synthetic delivery and a recent DNS change. This is a proposed alert-to-action trace, not a reported incident.

Short answer: use a CNAME for a tenant application subdomain when the platform supplies a hostname and that exact DNS name needs no other records; use A records when the published contract supplies IPv4 addresses. Neither choice configures company mail. Mail routing needs MX records, and an ordinary CNAME cannot share their owner name. At the zone apex, required SOA and NS records also rule out an ordinary CNAME. For this fintech scenario, favor customer-owned zones so application provisioning does not implicitly acquire control of company mail.

## What should have fired before the mail delivery page?

The earlier signal is a proposed DNS record set that violates the intended mail configuration. A provisioner asked to route a tenant application might try to assign a CNAME to the company domain, yet that name can already own MX records; the conflict exists before propagation, SMTP connection attempts, or any downstream delivery measurement. RFC 1034 defines the CNAME coexistence restriction, while RFC 5321 defines how SMTP finds mail exchangers. Treat the configuration conflict as a rejected change with an actionable explanation.

Keep mail separate.

For an illustrative company domain, `ledger.example` owns the company's MX records and `portal.ledger.example` is the tenant application name. A CNAME at the latter name can fit the application contract without replacing mail routing at the former. If the company instead wants mail addressed to `person@portal.ledger.example`, the application alias now occupies the exact name that would need MX records. Moving the application to another name is a concrete way to preserve both requirements. The addresses and names here are examples, not evidence of a deployed system.

An SLO should describe the delivery outcome the team can measure, with a stated observation point and latency objective. A correct DNS response alone cannot prove successful mail delivery. Conversely, a failed synthetic message needs enough context to distinguish a DNS configuration problem from a later SMTP or mailbox-processing failure; otherwise the page assigns ownership before the evidence does.

## Customer control is the default ownership decision

Customer-owned and platform-owned zones describe authority over changes. They don't prescribe the DNS record type, and they don't tell you whether authoritative DNS is managed or self-hosted. That distinction matters when a platform team compares buying a service with building an automation layer: the provider may run the servers while the customer still approves every mail-routing change.

| Buy versus build decision | Useful boundary | Operational burden to budget |
| --- | --- | --- |
| Buy authoritative DNS and build customer-approved provisioning | Customer retains the company zone; platform requests the application record | Approval latency, credential scope, and reconciliation across customer zones |
| Buy authoritative DNS and build platform-controlled zone automation | Platform owns changes inside its assigned zone | Mail configuration review, rollback authority, and support ownership if mail is included |
| Build and operate authoritative DNS | Zone control is explicit in the operating agreement | DNS service capacity, availability, maintenance, and on-call coverage |

Choose customer control for this job because pointing company mail at a provider should not require transferring the company's wider DNS change authority. The trade-off is coordination: provisioning must wait for a customer change or use narrowly authorized automation. Choose platform control only when the platform is deliberately responsible for that namespace, including its mail configuration if mail is in scope, and can fund the operational duties. Faster record creation is a weak reason to inherit a company-wide mail dependency.

Delegating a child zone creates a narrower authority boundary, but it also creates a zone apex at that child name. An ordinary CNAME is therefore unsuitable at the delegated apex too. A separate application name below that apex can still be an alias.

## When should a tenant subdomain use a CNAME record instead of apex addresses?

A CNAME expresses an alias to another DNS name. An A record publishes an IPv4 address. A records can coexist with MX records at an owner name, but adding an A record does not establish the intended mail provider relationship. RFC 5321 includes implicit MX behavior when no MX records exist; relying on that fallback is a different configuration from explicitly publishing the provider's designated mail exchangers.

The MX exchange name must not be an alias, as clarified by RFC 2181. Check that boundary separately from the company's own name: moving the CNAME away from `ledger.example` does not repair an MX target that is itself a CNAME. Use the provider's prescribed exchange names and preference values rather than deriving them from the application's hostname. In MX preference ordering, lower numbers are preferred.

This also limits what an apex workaround can promise. A DNS service may offer an alias-like feature that returns address records, but its behavior is a service-specific contract; it does not make a standard CNAME coexist with MX, SOA, or NS records. For an apex application endpoint, accept address records only when their maintenance is part of the platform's published routing contract. Otherwise, choose a separate application subdomain.

Mail authentication is another review surface. RFC 7489 defines DMARC policy discovery using a TXT record at a name beginning with `_dmarc`; configuring MX records does not configure that policy. Preserve authentication records during a routing change and review authentication separately, without claiming that a successful MX lookup establishes message acceptance or domain alignment.

## Instrument the proposed change and the observed result

Add a preflight check to the provisioning transaction before publishing records. Give it the intended final record set, rather than only the newly requested record, so it can detect a CNAME that would collide with existing mail data. The following Go example checks two local invariants: no CNAME at a mail owner, and exact agreement with the approved MX set. Values 10 and 20 are illustrative preferences, not universal provider defaults.

```go
package mailplan

import (
    "fmt"
    "strings"
)

type MX struct {
    Preference uint16
    Exchange   string
}

func dnsName(s string) string {
    return strings.ToLower(strings.TrimSuffix(s, "."))
}

// Validate compares one owner's final MX set with its approved plan.
// Names must already be valid ASCII DNS names.
func Validate(hasCNAME bool, actual, expected []MX) error {
    if hasCNAME {
        return fmt.Errorf("mail owner cannot be a CNAME")
    }
    if len(expected) == 0 {
        return fmt.Errorf("approved MX plan is empty")
    }
    want := make(map[MX]struct{}, len(expected))
    for _, mx := range expected {
        mx.Exchange = dnsName(mx.Exchange)
        if _, exists := want[mx]; exists {
            return fmt.Errorf("duplicate MX in approved plan")
        }
        want[mx] = struct{}{}
    }
    if len(actual) != len(want) {
        return fmt.Errorf("MX set size differs from approved plan")
    }
    for _, mx := range actual {
        mx.Exchange = dnsName(mx.Exchange)
        if _, ok := want[mx]; !ok {
            return fmt.Errorf("unexpected MX: %d %s", mx.Preference, mx.Exchange)
        }
        delete(want, mx)
    }
    return nil
}

func ExamplePlan() []MX {
    return []MX{
        {Preference: 10, Exchange: "mx1.mail.example."},
        {Preference: 20, Exchange: "mx2.mail.example."},
    }
}
```

This function does not query DNS, validate delegation, or check whether an exchange target is an alias. Those are separate integration checks. Exercise the local validator with a CNAME conflict, a missing exchanger, a changed preference, duplicate entries, and an unchanged set; then check the published records through authoritative and recursive resolution and run an authorized delivery probe. Keep a saved, approved configuration available for rollback.

Record the zone owner, affected DNS name, intended MX set, change identifier, and validation outcome with the change. Observe SMTP response classes and probe delivery latency separately from DNS lookup results. Avoid putting mailbox addresses into metric labels; per-domain diagnostics can live in access-controlled logs, while aggregate metrics remain usable for capacity planning. The useful dashboard connects a failed delivery to its configuration change without requiring the on-call to infer that relationship from timestamps alone.

Budget the checks.

For example, polling 600 configured mail domains every 60 seconds implies 10 scheduled checks per second before extra resolver queries, retries, or delivery probes. That is arithmetic for a hypothetical plan, not a capacity measurement. Inventory the number of queries and messages each check generates, stagger execution, bound concurrency, and test the resulting load before treating the monitor as cheap background work. Buying DNS does not remove that workload from the platform's roadmap.

## Tune the page around evidence of user impact

Keep two paths: reject a conflicting proposed configuration immediately, and page for observed delivery failure according to the team's SLO and error-budget policy. A rejected change needs a clear response to the requester; it does not automatically justify waking the mail on-call. Resolver observations after a change also need the previous records' TTLs and observation times attached, because cached answers can differ during a transition.

No universal threshold fits.

The customer-owned default remains appropriate while the platform owns tenant application provisioning and the customer owns company mail. Revisit that decision when the service contract transfers mail responsibility, then assign the approval, monitoring, and rollback work explicitly. Close the alert design with its false-positive cost: paging on one stale answer can interrupt the on-call and tempt an unnecessary rollback, whereas waiting through repeated failed deliveries can consume the delivery error budget. Choose the evaluation window from the delivery objective, documented cache behavior, and probe coverage, and review false pages alongside missed failures.

## Further reading

### References

- RFC 1034, Domain Names: Concepts and Facilities, including CNAME behavior: https://datatracker.ietf.org/doc/html/rfc1034
- RFC 1035, Domain Names: Implementation and Specification, including MX record fields: https://datatracker.ietf.org/doc/html/rfc1035
- RFC 2181, Clarifications to the DNS Specification, including alias restrictions on MX targets: https://datatracker.ietf.org/doc/html/rfc2181
- RFC 5321, Simple Mail Transfer Protocol, including mail exchanger resolution: https://datatracker.ietf.org/doc/html/rfc5321
- RFC 7489, Domain-based Message Authentication, Reporting, and Conformance: https://datatracker.ietf.org/doc/html/rfc7489
