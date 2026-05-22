# OpenConnect local patch notes

This file records what was changed in the local OpenConnect 9.12 source tree for the Cisco AnyConnect / SAML / CSD flow used with `site.domain.com`.

## Goal

The original upstream `openconnect` could not complete this VPN login flow end-to-end.

Observed failures along the way:

1. SSO flow with tunnel group in URL path (`/nonenterprise`) lost the original `urlpath` and later posted to `/`, causing `404`.
2. Some SSO responses did not set `sso-v2-browser-mode=external`, so CLI fell into `No SSO handler`.
3. This VPN/browser flow did not return the token via `http://localhost:29786/...`; instead the browser stored `acSamlv2Token` as a cookie on `site.domain.com`.
4. After auth succeeded, the CSTP `CONNECT /CSCOSSLC/tunnel` stage still returned `401` unless additional browser-side cookies were sent.

## Files changed

- `auth.c`
- `library.c`
- `hpke.c`
- `cstp.c`
- `openconnect-internal.h`

## Changes that look like real upstream candidates

These are the parts that seem generally useful and worth extracting into a proper contribution.

### 1. Preserve `urlpath` through browser/SAML auth

File:

- `auth.c`

What changed:

- Saved the original `vpninfo->urlpath` near the start of `cstp_obtain_cookie()`.
- When the XML auth form had no explicit action and OpenConnect fell back to `/`, restored the original path for the follow-up POST instead of blindly redirecting to root.

Why:

- For tunnels addressed as `https://host/<group>`, the browser/SAML flow can otherwise lose the group path and later send `POST /`, which produces `404`.

This matches already reported upstream issues:

- `#674` Loss of urlpath through browser-based authentication  
  https://gitlab.com/openconnect/openconnect/-/work_items/674
- `#737` SAML with tunnel group (as url path) broken, `POST /` gets `404`  
  https://gitlab.com/openconnect/openconnect/-/work_items/737

This is the cleanest and strongest upstream candidate from the whole patch set.

### 2. Better fallback when SSO metadata is incomplete

File:

- `library.c`

What changed:

- If the server advertises SSO but does not set `sso-v2-browser-mode=external`, and an external browser is configured, the code no longer fails immediately with `No SSO handler`.

Why:

- Some Cisco ASA/FTD deployments appear to omit `sso-v2-browser-mode` even though the only realistic CLI path is an external browser.

This is related to upstream reports such as:

- `#718` "No SSO handler" with unexpected SAML type  
  https://gitlab.com/openconnect/openconnect/-/work_items/718
- `#425` CLI/webview handling gap  
  https://gitlab.com/openconnect/openconnect/-/work_items/425
- `#475` Browser launch issues on macOS  
  https://gitlab.com/openconnect/openconnect/-/work_items/475

Important note:

- The fallback itself seems generally useful.
- The exact continuation used here after browser launch is **not** upstream-quality yet; see the next section on local hacks.

## Local hacks / environment-specific workarounds

These were useful to get this one VPN working, but they should **not** be proposed upstream in their current form.

### 3. Manual SSO token entry from browser cookie

Files:

- `hpke.c`
- `library.c`
- `openconnect-internal.h`

What changed:

- Added `handle_external_browser_manual()`.
- After launching the browser, the client prompts on the terminal:
  - paste `acSamlv2Token`
  - optionally paste `CSRFToken`
- Added local state fields to store those values.
- Fed the pasted token back into the auth form as the SSO token.

Why this was needed:

- In this environment, the browser never called back to `localhost:29786`.
- Instead, login success resulted in browser cookies on `site.domain.com`.

Why this is not upstream-ready:

- It is interactive and manual.
- It assumes specific Cisco cookie names.
- It is a rescue path for broken/unsupported callback behavior, not a proper generic design.

### 4. Hardcoded companion cookies for tunnel setup

Files:

- `library.c`
- `cstp.c`

What changed:

- Added browser-derived / Cisco-specific cookies into the runtime cookie jar:
  - `acSamlv2Token`
  - `acsamlcap=v2`
  - `webvpnlogin=1`
  - `ClientCertAuthFailed=1`
  - `webvpnLang=en`
  - optional `CSRFToken=<...>`
- Changed CSTP `CONNECT` request assembly so it no longer sent only `webvpn=...`.
- Made `CONNECT` send the cookie jar instead.
- Put `webvpn` first in the `Cookie:` header and skipped `sdesktop`.

Why:

- In this VPN flow, auth completed successfully, but `CONNECT /CSCOSSLC/tunnel` still returned `401 Unauthorized` until extra browser-side state was included.

Why this is not upstream-ready:

- Cookie names and values are Cisco-flow-specific.
- It is not proven that sending all those cookies is the correct general rule.
- The ordering / exclusion logic (`webvpn` first, omit `sdesktop`) was learned empirically for this environment.

Potential future upstream direction:

- Investigate whether CSTP should support a more general "forward all auth cookies needed by the tunnel" model.
- But that should be based on protocol reasoning and wider compatibility testing, not on this local hardcoded set.

## What actually made the final connection work

The final successful chain was roughly:

1. Keep the original tunnel-group URL path through SSO.
2. Allow external-browser fallback even when `sso-v2-browser-mode` is missing.
3. Manually capture `acSamlv2Token` from the browser cookie.
4. Feed the token back into auth reply.
5. Include additional Cisco/browser cookies in CSTP `CONNECT`.

Of these, only steps 1 and maybe 2 look like strong upstream material right now.

## Suggested split for a future contribution

### Candidate patch series A: likely upstreamable

1. `auth.c`: preserve `urlpath` through browser/SAML flow when form action defaults to `/`.
2. `library.c`: improve SSO external-browser fallback when metadata is incomplete.

### Candidate patch series B: keep local for now

1. manual token prompt from browser cookies
2. optional manual CSRF token prompt
3. hardcoded Cisco cookie injection
4. CSTP cookie-header behavior tuned for this environment

## Recommended next step before opening an upstream MR

Before contributing upstream, it would be best to:

1. Extract the `auth.c` fix into its own small patch.
2. Extract the minimal `No SSO handler` fallback into a separate patch.
3. Drop all manual prompts and Cisco-specific cookie hardcoding from the proposed series.
4. Reference upstream issues `#674`, `#737`, and probably `#718` in the commit messages / MR description.

## Notes

This patch set was built to get one real VPN working under time pressure. It contains both:

- useful protocol/flow fixes, and
- tactical hacks to bridge one specific Cisco deployment.

The point of this document is to help separate those two before any public contribution.
