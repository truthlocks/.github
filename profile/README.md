<!--
Truthlocks Organization Profile README
File: profile/README.md (recommended)
Docs: https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile
-->

# Truthlocks

**Truthlocks is a verification layer for the internet — making receipts, certificates, documents, and digital files instantly verifiable and tamper-evident.**

When something is issued through Truthlocks, it gets a cryptographic proof that can be verified later (online or offline) without relying on “trust me” screenshots, edited PDFs, or guesswork.

---

## What Truthlocks does

- **Issue tamper-evident proofs** for receipts, certificates, invoices, permits, and other important records
- **Verify authenticity and integrity** — confirm who issued it and whether it has been modified
- **Preserve privacy** — proofs can be verified without exposing the underlying document contents publicly
- **Support real-world workflows** — B2C, B2B, B2G, and B2B2C verification use-cases

---

## Why this matters

The internet is full of **forged documents, edited screenshots, and fake receipts**.

Truthlocks helps the world move from:

> **“Trust me.”**  
to  
> **“Verify it.”**

---

## Core ideas (simple version)

- We create a unique cryptographic fingerprint of a file
- An issuer signs that fingerprint to prove authenticity
- Anyone can verify the proof later and detect tampering

---

## Status

Truthlocks is actively being built and hardened for production use, with a focus on:
- multi-tenant security and isolation
- role-based access control (RBAC)
- audit trails and operational reliability
- issuer onboarding and consumer verification experiences

---
# Security Policy

## Reporting a Vulnerability

Truthlocks takes security seriously. If you discover a security vulnerability, we would appreciate it if you could report it to us privately.

Please do **NOT** open a public issue on GitHub for security vulnerabilities.

### How to Report

Email us at **security@truthlocks.com**.

We will acknowledge your report within 48 hours and provide a timeline for remediation based on the internal [Vulnerability Severity Rubric](docs/security/vuln-management/SEVERITY.md).

## Responsible Disclosure

For more information on our disclosure policy, safe harbor for researchers, and prohibited activities, please see our [Responsible Disclosure Policy](docs/security/vuln-management/DISCLOSURE.md).

## Scope

The scope of our security program is documented in [docs/security/threat-model/OVERVIEW.md](docs/security/threat-model/OVERVIEW.md) and periodically updated in [docs/security/pentest/SCOPE.md](docs/security/pentest/SCOPE.md).

## Compliance & Privacy

For information regarding our compliance certifications (SOC 2, etc.) and privacy practices, please visit our [Trust Center](https://www.truthlocks.com/trust).

## Repository access & legal notice (IMPORTANT)
[![Protected by Truthlocks](https://verify.truthlocks.com/badge/87dd31db-f52d-45c0-9440-f5018a5ecfbd)](https://verify.truthlocks.com/proof/87dd31db-f52d-45c0-9440-f5018a5ecfbd)
### Proprietary Source Code
**All code in the Truthlocks repositories is proprietary and confidential.**

- **Do not copy, reuse, redistribute, or publish** any part of this codebase.
- **Do not fork** this repository to a public location.
- **Do not use** this repository (or any portion of it) to build competing or derivative products.

Unless you have **explicit written permission** from Truthlocks, you are granted **no license** to use, modify, or distribute this software.

> © Truthlocks. All rights reserved.

---

## Contact

For enterprise partnerships, integrations, or verification use-cases, reach out via the team channels associated with this organization.

---
