---
title: Cryptographic discovery
---

# Cryptographic discovery

qSearch identifies the cryptographic assets on a host and in designated directories, assigns a migration priority to each asset, and produces audit reports.

## Scope

| Domain | Objects examined |
| --- | --- |
| Host | Installed cryptographic libraries, system cryptography policy, certificate stores. |
| Designated directories | Source code, configuration files, certificate and key files. |

Excluded from the directory scan: media, archives, executables, office documents, and dependency and build directories (`node_modules`, `site-packages`, `target`, `dist`).

## Classification

| Class | Criterion |
| --- | --- |
| **P1** | Quantum-vulnerable asset that protects confidentiality: key establishment, encrypted connections, or stored key material. Recorded traffic is exposed to later decryption. |
| **P2** | Quantum-vulnerable signature or authentication mechanism. |
| **P3** | Legacy algorithm (3DES, RC4, MD5) or asset subject to review. |

## Replacement mapping

| Function | Replacement |
| --- | --- |
| Key establishment, encrypted connections | ML-KEM-768; `X25519MLKEM768` for TLS 1.3 |
| Signature, authentication | ML-DSA-65 |
| 3DES, RC4 | AES-256-GCM |
| MD5 | SHA-384 |

## Readiness metric

`R = N_pq / (N_pq + N_qv)`

`N_pq` is the number of findings that use post-quantum algorithms, and `N_qv` the number of quantum-vulnerable findings. `R` is reported as a percentage.

## Output artifacts

**Open report folder** in Veloce Desktop opens `Documents/Veloce Reports/automatic`.

| File | Format | Content |
| --- | --- | --- |
| `findings.json` | JSON | Complete set of findings. |
| `findings.csv` | CSV | Findings in tabular form. |
| `cbom.cdx.json` | CycloneDX 1.6 | Cryptographic bill of materials (CBOM). |
| `evaluation.json` | JSON | Assets with priority, replacement, and readiness metric. |
| `m2302-inventory.json` | JSON | Inventory in the structure required by OMB M-23-02. |
| `executive-summary.txt` | Text | Summary for non-technical readers. |
| `workbook-discovery-findings.csv` | CSV | Input for the "Discovery Findings" sheet of the Light Rider CBOM workbook. |
| `workbook-scanning-log.csv` | CSV | Input for the "Scanning Log" sheet of the same workbook. |

## Relation to policy

U.S. federal directives on the post-quantum transition, from OMB M-23-02 to Executive Order 14412, require a cryptographic inventory prior to migration. The CycloneDX CBOM and `m2302-inventory.json` correspond to that requirement (see [U.S. Quantum Policy](/pqc/policy)).

## Related pages

- [Veloce Desktop](/pqc/desktop): the qSearch page.
- [Quickstart](/pqc/quickstart): installation and initial scan.
- [SDK & CLI reference](/pqc/sdk-reference): `qsearch` commands.
