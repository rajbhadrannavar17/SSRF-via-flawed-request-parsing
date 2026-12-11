# PortSwigger Lab Write-up: SSRF via Flawed Request Parsing

**Lab:** SSRF via flawed request parsing  
**Platform:** PortSwigger Web Security Academy  
**Authorization:** Intentionally vulnerable, user-provided training lab  
**Status:** Solved (as shown in the supplied screenshot)

## Overview

This lab demonstrates how inconsistent HTTP request parsing can undermine server-side request forgery (SSRF) defenses. The application rejects a modified `Host` header in an ordinary request, but behaves differently when the request target uses absolute-form syntax. This discrepancy allows the request to reach an unintended backend destination.

The exercise uses this behavior to identify an internal administrative service and complete the lab's intended user-deletion action. All testing described here is limited to the designated Web Security Academy instance.

## Key Observation

The normal home-page request succeeds with the expected host, while changing its `Host` header is rejected. Repeating the request with an absolute URL in the request line changes the result: the altered `Host` value no longer receives the same validation response. This indicates that different components may be interpreting different request fields when validating the destination and routing the request.

An out-of-band interaction observed through Burp Collaborator provides evidence that the application makes a server-side request influenced by the crafted request. The lab can then be completed by using that behavior to reach the internal admin interface.

## Walkthrough Summary

1. Send a successful home-page request to Burp Repeater and compare the normal request with one that has a modified `Host` header.
2. Change the request target to an absolute URL for the lab and repeat the comparison. Note the changed response behavior.
3. Use a Burp Collaborator payload in the lab request and check for an interaction. This confirms a server-side request in the controlled lab.
4. In Burp Intruder, vary the destination value over the lab's stated internal address range. Keep the target pinned to the Academy lab and disable automatic synchronization of the `Host` header with the target. Identify the response that differs from the baseline.
5. In Repeater, request the administrative path through the identified internal destination and inspect the response for the deletion form and its current CSRF/session requirements.
6. Submit the lab's intended deletion action for the designated test user using the CSRF token and session state issued by the lab. Confirm success using the Academy completion banner.

The precise internal address and CSRF/session values are instance-specific and should be taken from the active lab response rather than copied from another run.

## Evidence

The supplied screenshot shows the Academy page displaying **“Congratulations, you solved the lab!”**

![Solved PortSwigger Academy lab](evidence/ssrf-flawed-request-parsing-solved.png)

## Root Cause

The request-processing path does not consistently validate and use a single canonical destination. One layer validates the conventional `Host` header, while another path appears to honor the absolute-form request target or a conflicting authority value. When a proxy, middleware, and application server parse these fields differently, a request can pass one layer's checks and be routed elsewhere by another.

This is a request-parsing and trust-boundary failure, not merely a missing blocklist entry. Validating one representation of the destination while routing based on another creates a parser differential that can expose internal-only services.

## Impact

In a production deployment, a parsing discrepancy of this kind may let an attacker induce server-side requests to destinations that are not directly reachable from the attacker. Depending on network placement and authorization controls, this can expose internal services or administrative functionality.

The practical impact depends on reachable destinations, backend permissions, and whether internal services independently authenticate and authorize requests.

## Remediation

- Parse and normalize the request target once, then use that canonical value for both validation and routing.
- Reject ambiguous or unsupported request-target forms at the edge, including conflicting authority information.
- Enforce an explicit outbound destination policy (allowlist where practical) and block access to loopback, link-local, private, and otherwise restricted address ranges after DNS resolution.
- Re-validate destinations after redirects and DNS resolution; guard against alternate IP encodings and DNS rebinding.
- Require independent authentication and authorization on internal administrative services. Do not rely on network location alone.
- Add regression tests for origin-form and absolute-form requests, conflicting authority values, redirects, and resolved addresses.
- Log the canonical destination and the policy decision so rejected or unexpected requests can be investigated.

## Takeaways

- A rejected `Host` header does not prove that every request-target form is safely handled.
- Compare how intermediaries and the application interpret the same request.
- Out-of-band evidence is useful for confirming that a backend request occurred.
- Internal services should enforce their own access controls even when network-level restrictions exist.
