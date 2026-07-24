# Chrome Manifest V2 Sunset Readiness Sprint

An independent, bounded, source-backed readiness review for maintainers who need to move one Chrome extension through the final Manifest V2 sunset without handing over store credentials.

**Fixed price:** $145  
**Turnaround:** one business day after funded start and receipt of a sanitized source snapshot  
**Scope:** one extension, up to 15,000 source lines, one release target

## Visual proof card

![Chrome Manifest V2 Sunset Readiness Sprint card showing the August 31, 2026 removal deadline and four review outputs](assets/chrome-mv2-sunset-readiness-card.png)

Editable SVG, raster preview, accessibility text, source mapping, and originality details are documented in [`VISUAL_MANIFEST.json`](VISUAL_MANIFEST.json) and [`VISUAL_PROVENANCE.md`](VISUAL_PROVENANCE.md).

## What you receive

- `READINESS_REPORT.md` with file-referenced blockers and severity
- `PERMISSION_MATRIX.csv` mapping requested permissions to declared features
- `SERVICE_WORKER_FINDINGS.md` covering lifecycle, state, listeners, timers, and network calls
- `RELEASE_CHECKLIST.md` covering package contents, policy disclosures, and verification
- one clarification pass on the delivered report

## Why this exists now

Chrome's official timeline says all remaining Manifest V2 extensions will be removed from the Chrome Web Store on **August 31, 2026**. The current platform also requires Manifest V3, service-worker-aware background logic, narrow permissions, and accurate data-use disclosures.

This sprint turns those requirements into a prioritized, file-referenced release plan. It does not promise store approval.

## Safe intake

Open the public intake issue with only non-sensitive metadata. Do **not** paste source code, credentials, private repository links, user data, store tokens, unpublished security findings, or payment details.

No work starts until the scope is confirmed and funded through an owner-controlled existing payment or contracting path outside GitHub.

## Boundaries

No Chrome Web Store login or submission. No publisher-account access. No token handling. No legal certification. No malware analysis. No implementation work unless separately scoped. No review of code the buyer is not authorized to share.

This service is not affiliated with or endorsed by Google or the Chrome Web Store.

See [OFFER.md](OFFER.md), [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md), [PRIVACY_SECURITY.md](PRIVACY_SECURITY.md), and [SOURCES.md](SOURCES.md).
