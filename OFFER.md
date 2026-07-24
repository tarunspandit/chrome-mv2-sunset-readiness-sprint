# Chrome Manifest V2 Sunset Readiness Sprint

## Buyer and platform

- **Buyer:** maintainer or engineering lead responsible for one existing Chrome extension
- **Public proof and intake:** GitHub repository plus one privacy-safe issue
- **Contract and payout path:** written scope confirmation followed by a funded receipt through an existing owner-controlled contracting or payment rail outside GitHub
- **Independence:** this is an independent review service and is not affiliated with or endorsed by Google or the Chrome Web Store

## Price, scope, and turnaround

- **Price:** $145 fixed
- **Scope:** one extension, up to 15,000 source lines, one release target
- **Turnaround:** one business day after funded start and complete sanitized intake
- **Revision:** one clarification pass within two business days of delivery
- **Named cash event:** one qualified extension maintainer confirms scope and funds one $145 sprint

## Deliverables

1. `READINESS_REPORT.md` with file-referenced findings ranked Blocker / High / Medium / Note.
2. `PERMISSION_MATRIX.csv` mapping each requested permission and host permission to a supplied feature.
3. `SERVICE_WORKER_FINDINGS.md` covering listener registration, lifecycle, durable state, timers, DOM use, and network calls.
4. `RELEASE_CHECKLIST.md` covering manifest, package contents, remotely hosted code, policy disclosures, tests, and rollback readiness.
5. One clarification pass on the delivered report.

## Exclusions

- Chrome Web Store login, submission, appeal, publisher transfer, or account work
- credentials, tokens, cookies, private keys, private-repository invitations, or production user data
- legal or regulatory certification
- malware forensics, penetration testing, exploitation, or adversarial testing of third-party systems
- implementation, refactoring, test writing, or release engineering unless separately scoped and funded
- review of code or data the buyer is not authorized to share
- any guarantee of Chrome Web Store acceptance

## Proof

The public package contains the exact review checklist, a fictional sample report, acceptance criteria, privacy and security boundaries, and links to official Chrome documentation. Every material finding in a paid delivery must cite a file, manifest key, package entry, or supplied listing field and an applicable official source.

## Acceptance criteria

The sprint is accepted when the deliverables satisfy every item in [`ACCEPTANCE_CRITERIA.md`](ACCEPTANCE_CRITERIA.md), including source identity, evidence-backed severity, explicit limitations, and removal of credentials, buyer data, and private absolute paths from shareable output.

## Tailored proposal copy

> I will review one Chrome extension against the current Manifest V3 migration, service-worker lifecycle, permission-minimization, packaging, and Web Store policy requirements. You will receive file-referenced blockers, a permission matrix, service-worker findings, and a prioritized release checklist within one business day of funded start. I do not need your Chrome Web Store login or publisher credentials, and I do not promise store approval. Send only a public repository and commit SHA or arrange a separately approved private transfer for a sanitized source snapshot you are authorized to share.

## Attachments

- [`CHECKLIST.md`](CHECKLIST.md) — exact review coverage
- [`SAMPLE_REPORT.md`](SAMPLE_REPORT.md) — fictional output example
- [`ACCEPTANCE_CRITERIA.md`](ACCEPTANCE_CRITERIA.md) — completion test
- [`PRIVACY_SECURITY.md`](PRIVACY_SECURITY.md) — intake and handling boundaries
- [`SOURCES.md`](SOURCES.md) — official references and verification date
- [buyer-intake issue template](.github/ISSUE_TEMPLATE/request-readiness-review.md) — non-sensitive scope fields

## Evidence required

Before work starts:

- public repository URL and exact commit SHA, or SHA-256 of a sanitized archive;
- buyer confirmation that they are authorized to share the material;
- written confirmation of the bounded scope;
- funded receipt through an existing owner-controlled rail.

For delivery:

- reviewed source identity;
- file and line references for every material finding;
- official-source links;
- deterministic hashes for shareable deliverables;
- explicit limitations and not-provided items;
- confirmation that the report contains no credentials, buyer user data, or private absolute paths.
