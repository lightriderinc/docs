---
title: What is Light Rider PQC?
---

# What is Light Rider PQC?

Light Rider PQC is Veloce. It finds the cryptography on your computers that a quantum computer can break, ranks what to migrate first, and shows the post-quantum algorithms that replace it.

## Veloce Desktop

| Page | What it does |
| --- | --- |
| **Dashboard** | Shows whether the cryptographic module on this computer is working. |
| **qSearch** | Finds cryptography on the computer and in your project folders, ranks every asset from P1 to P3, and recommends a replacement. |
| **Key exchange** | Runs an ML-KEM-768 key exchange between two computers. |

## Downloads

| System | File | Pages available |
| --- | --- | --- |
| Windows 10 and 11, x86-64 | `.msi` or `.zip` | qSearch |
| macOS 13 or later | `.dmg` | qSearch |
| Linux x86-64 | `.tar.gz` | Dashboard, qSearch, Key exchange |

## Cryptography

- **Classical algorithms and random generator:** wolfCrypt v5.2.1, FIPS 140-3 certificate #4718.
- **Post-quantum:** ML-KEM-768 (FIPS 203) and ML-DSA-65 (FIPS 204), provided beside the FIPS 140-3 boundary.
- **Compliance:** compare your operating system and processor with the tested configurations listed on certificate #4718.

## Next steps

- [Quickstart](/pqc/quickstart): installation and first scan.
- [Veloce Desktop](/pqc/desktop): the three pages.
- [Cryptographic discovery](/pqc/discovery): scan scope, priority, and reports.
- [Key exchange between two computers](/pqc/key-exchange): procedure.
- [U.S. Quantum Policy](/pqc/policy): federal directives.
