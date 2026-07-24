# Synthetic sample report

This example is fictional and contains no buyer code.

## Identity

- Fixture: `synthetic-clock-extension`
- Source hash: `example-only`
- Review target: Chrome stable, Manifest V3

## Blocker — asynchronous event listener registration

**Evidence:** `src/service-worker.js:18-27` registers `chrome.runtime.onMessage` only after an awaited storage read.

**Impact:** the extension service worker may be started for an event before the listener is registered, causing the event to be missed.

**Direction:** register the listener synchronously at module top level. Resolve storage inside the handler or initialize state without delaying listener registration.

**Source:** Chrome's service-worker migration guide, “Register listeners synchronously.”

## High — unexplained broad host permission

**Evidence:** `manifest.json` requests `https://*/*`, while the supplied feature inventory names only `https://calendar.example/*`.

**Impact:** the request exceeds the documented single purpose and increases review and user-trust risk.

**Direction:** narrow the host permission to the required origin, or use optional host permissions if access is user-triggered.

**Source:** Chrome Web Store “Use of Permissions” policy.

## Medium — state depends on a global variable

**Evidence:** `src/service-worker.js:4` stores the last selected calendar in a module global only.

**Impact:** service-worker shutdown can discard the value between events.

**Direction:** store durable state in `chrome.storage` and treat memory as a cache only.

## Limitations

This sample is a release-readiness review, not a security audit, legal opinion, or guarantee of store acceptance.
