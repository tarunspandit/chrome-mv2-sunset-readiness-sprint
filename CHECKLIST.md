# Review checklist

## Source identity and package

- [ ] Record source commit or sanitized archive SHA-256
- [ ] Inventory files that enter the release package
- [ ] Confirm version, minimum Chrome version, and update path
- [ ] Detect unexpected archives, caches, source maps, credentials, and private paths

## Manifest V3

- [ ] `manifest_version` is 3
- [ ] Background context uses an extension service worker where needed
- [ ] Background listener registration is synchronous
- [ ] Persistent global state is replaced with durable storage
- [ ] Long-running timers are reviewed for alarm/event alternatives
- [ ] DOM/window use is moved out of the service worker
- [ ] Network calls and remotely hosted executable code are reviewed
- [ ] Web-accessible resources are narrowly declared

## Permissions and privacy

- [ ] Every permission maps to a disclosed feature
- [ ] Narrowest available permission is used
- [ ] Host permissions are limited and explained
- [ ] Optional permissions are used where appropriate
- [ ] Data collection is necessary to the single disclosed purpose
- [ ] Listing, privacy disclosure, and runtime behavior agree

## Release readiness

- [ ] Extension has a narrow, understandable single purpose
- [ ] Core functionality works without dead dependencies
- [ ] Marketing copy accurately describes installation and behavior
- [ ] Package and listing assets satisfy current format rules
- [ ] Test evidence covers install, update, restart, idle wake-up, and permission denial
- [ ] Known limitations and rollback steps are documented
