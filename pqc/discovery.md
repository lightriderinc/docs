---
title: Cryptographic discovery
---

# Cryptographic discovery

qSearch finds the cryptography on a computer and in your project folders, ranks what to migrate first, and writes reports you can hand to an auditor.

## What is scanned

| Scope | Content |
| --- | --- |
| The computer | Installed cryptographic libraries, system cryptography policy, and certificate stores. |
| Folders you add | Source code, configuration files, and certificate and key files. |

To keep scans fast, qSearch skips media, archives, programs, and office documents, and the dependency and build folders inside a project such as `node_modules`, `site-packages`, `target`, and `dist`.

## Priority

| Priority | Rule |
| --- | --- |
| **P1** | Quantum-vulnerable and protects confidentiality: key establishment, encrypted connections, or stored key material. Traffic recorded today can be decrypted later. |
| **P2** | Quantum-vulnerable signatures and authentication. |
| **P3** | Legacy algorithms such as 3DES, RC4, and MD5, and items to review. |

## Replacement

| Use | Replacement |
| --- | --- |
| Key establishment or encrypted connections | ML-KEM-768, with `X25519MLKEM768` for TLS 1.3 |
| Signatures or authentication | ML-DSA-65 |
| 3DES, RC4 | AES-256-GCM |
| MD5 | SHA-384 |

## PQC readiness

The number of post-quantum findings divided by the sum of post-quantum and quantum-vulnerable findings.

## Reports

**Open report folder** in Veloce Desktop opens `Documents/Veloce Reports/automatic`.

| File | Format | Purpose |
| --- | --- | --- |
| `findings.json` | JSON | All findings. |
| `findings.csv` | CSV | Findings as a table. |
| `cbom.cdx.json` | CycloneDX 1.6 | Cryptographic bill of materials. |
| `evaluation.json` | JSON | Assets with priority, replacement, and readiness. |
| `m2302-inventory.json` | JSON | Inventory for OMB M-23-02 reporting. |
| `executive-summary.txt` | Text | Summary for non-technical readers. |
| `workbook-discovery-findings.csv` | CSV | For the "Discovery Findings" sheet of the Light Rider CBOM workbook. |
| `workbook-scanning-log.csv` | CSV | For the "Scanning Log" sheet of the same workbook. |

## Policy

U.S. federal directives on the post-quantum transition, from OMB M-23-02 through Executive Order 14412, require an inventory before migration. The CycloneDX CBOM and `m2302-inventory.json` are built for that reporting. See [U.S. Quantum Policy](/pqc/policy).

## Next steps

- [Veloce Desktop](/pqc/desktop): the qSearch page.
- [Quickstart](/pqc/quickstart): install and run your first scan.
- [SDK & CLI reference](/pqc/sdk-reference): `qsearch` on the command line.
