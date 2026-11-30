---
title: What is Light Rider PQC?
---

# What is Light Rider PQC?

Light Rider PQC (Veloce) is a system for cryptographic discovery and post-quantum migration. It identifies cryptographic assets that are vulnerable to a cryptanalytically relevant quantum computer (CRQC), assigns each asset a migration priority, and provides the post-quantum algorithms standardized by NIST.

## Components of Veloce Desktop

| Page | Function |
| --- | --- |
| **Dashboard** | Reports the operational state of the cryptographic module on the host. |
| **qSearch** | Performs cryptographic discovery on the host and in designated directories, classifies each asset by priority (P1 to P3), and specifies a replacement algorithm. |
| **Key exchange** | Executes an ML-KEM-768 key encapsulation exchange between two hosts. |

## Distribution

| Operating system | Format | Pages provided |
| --- | --- | --- |
| Windows 10 and 11, x86-64 | `.msi`, `.zip` | qSearch |
| macOS 13 or later | `.dmg` | qSearch |
| Linux x86-64 | `.tar.gz` | Dashboard, qSearch, Key exchange |

## Cryptographic basis

| Element | Specification |
| --- | --- |
| Classical algorithms and random bit generator | wolfCrypt v5.2.1, FIPS 140-3 certificate #4718 |
| Key encapsulation | ML-KEM-768 (FIPS 203), implemented adjacent to the FIPS 140-3 module boundary |
| Digital signature | ML-DSA-65 (FIPS 204), implemented adjacent to the FIPS 140-3 module boundary |
| Conformance | The operating system and processor are to be compared with the tested configurations listed on certificate #4718 |

## Related pages

- [Quickstart](/pqc/quickstart): installation and initial scan.
- [Veloce Desktop](/pqc/desktop): specification of the three pages.
- [Cryptographic discovery](/pqc/discovery): scope, classification, and output artifacts.
- [Key exchange between two computers](/pqc/key-exchange): protocol and procedure.
- [U.S. Quantum Policy](/pqc/policy): federal directives.
