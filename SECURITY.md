# Security Policy

## Reporting a Vulnerability

Please **do not** open public GitHub Issues or Discussions for unpatched security vulnerabilities.

- **Preferred channel:** Use GitHub Private Vulnerability Reporting on the affected repository (**Security → Advisories → Report a vulnerability**).
- **Binaric compiler, runtime, or UI issues:** Report at <https://github.com/lpreimesberger/Binaric/security/advisories/new>.

## Binaric Canon Packages & Cryptographic Reporting

Binaric Canon apps and libraries (`bhttpd`, `binaric-*`, etc.) publish signed `binaric-msg-v1` advisories and retractions inside GitHub Security Advisories. See [`CANON_SECURITY.md`](https://github.com/lpreimesberger/Binaric/blob/main/CANON_SECURITY.md) for envelope formats, verification, and disclosure workflows.

Reporters and automated security agents may optionally attach a signed `binaric advisory create` envelope referencing the affected 64-hex BLAKE3 `core_hash` and an optional deterministic `--witness` reproducer.

## Response & Disclosure

- **Acknowledgment:** Best-effort within **3–5 business days**.
- **Coordinated disclosure:** Target window of **30–90 days** depending on severity and downstream impact.

## Nonprofit & Bug Bounty Policy

Projects maintained with **Creative Artistic Technology Camp (CAT Camp)** (<https://github.com/thatcatcamp>), a 501(c)(3) nonprofit organization, do not offer paid bug bounties. Reporter credit (or anonymity) is provided on request.
