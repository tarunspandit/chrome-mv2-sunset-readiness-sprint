# Acceptance criteria

The sprint is accepted when all of the following are delivered:

1. The reviewed source identity is recorded by repository URL plus commit SHA, or by a SHA-256 hash for a sanitized archive.
2. Every Blocker, High, or Medium finding cites a file path and line range, manifest key, package entry, or supplied listing field.
3. Each finding includes impact, official source, and a concrete remediation direction.
4. The report explicitly covers manifest version, background execution model, permissions, remotely hosted code, package inventory, and store disclosure consistency.
5. The permission matrix distinguishes required, optional, and unexplained permissions.
6. The release checklist has pass, fail, not-applicable, or not-provided for every item.
7. No credentials, secrets, private absolute paths, or buyer user data appear in the shareable report.
8. Limitations and unverified areas are stated; the report does not promise store approval.
9. One clarification pass is completed within two business days of delivery.
