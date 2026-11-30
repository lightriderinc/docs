---
title: Cryptographic discovery
---

# Cryptographic discovery

qSearch finds where cryptography lives across your source code and your running hosts, whether it is quantum-vulnerable or not. It ranks what to migrate first and writes reports you can hand to an auditor or paste into a compliance workbook.

## Three modes

- **`scan`** walks a source tree looking for cryptographic patterns and PEM certificates.

  ```bash
  bin/qsearch scan /path/to/codebase --out qsearch-out
  ```

- **`system`** inventories the cryptography present on the host. On Linux: installed crypto libraries (SHA-256 fingerprinted), kernel crypto API algorithms and FIPS mode, SSH host keys and the `sshd` algorithm policy, the certificate store, TLS policy files, and running processes with crypto libraries loaded. On Windows and macOS: installed cryptographic libraries, system cryptography policy, and certificate stores.

  ```bash
  bin/qsearch system --out host-inventory
  ```

  Run as root or administrator for full coverage. Entries qSearch cannot read are reported as explicit blind spots, never guessed.

- **`auto`** (1.3) combines both in one run and one report: the host inventory plus every folder you name. This is the mode Veloce Desktop uses.

  ```bash
  bin/qsearch auto --root /path/to/codebase --root /another/folder --out discovery
  ```

  Add `--no-system` to leave out the host inventory.

The agent CLI reaches the same scanner: `veloce scan /path/to/codebase` and `veloce system-scan`.

## Which files are read

(1.3) To keep a scan fast, the source scan decides from a file's name whether to read it.

| File or folder | Treatment |
| --- | --- |
| Source code and configuration files | Read in full, up to 4 MB. |
| Certificate and key files (`.pem`, `.crt`, `.cer`, `.key`, `.csr`, `.pub`, and similar) | Read in full. |
| Images, video, archives, programs, office documents, fonts, databases, logs | Not opened. |
| Files of an unknown type | The first 8 KB is read. The file is scanned only if that part is certificate or key text. |
| Dependency, cache, and build folders (for example `.git`, `node_modules`, `site-packages`, `target`, `build`, `dist`) | Not entered. |
| Symbolic links | Not followed. |

Two consequences to know about:

- Third-party dependencies are outside the source scan. Installed cryptographic libraries are covered by the host inventory instead.
- A certificate that starts deep inside a file of an unknown type is not found.

`qsearch-run.log` in the output folder records how many files were seen, scanned, and skipped.

## Evaluation and priority

(1.3) Every run evaluates its own findings. The rules are fixed and run offline.

| Priority | Rule |
| --- | --- |
| **P1** | Quantum-vulnerable, high risk, and the cryptography protects confidentiality: key establishment, encrypted connections, or stored key material. Traffic recorded today can be decrypted later. |
| **P2** | Quantum-vulnerable, high risk, any other use: digital signatures and authentication. |
| **P3** | Quantum-vulnerable, medium risk: legacy algorithms such as 3DES, RC4, and MD5, and items that need review. |
| None | Findings that are already post-quantum, and context findings. |

Each asset also gets a recommended replacement:

| Use | Replacement |
| --- | --- |
| Key establishment or encrypted connections | ML-KEM-768, with `X25519MLKEM768` for TLS 1.3 |
| Signatures or authentication | ML-DSA-65 |
| 3DES, RC4 | AES-256-GCM |
| MD5 | SHA-384 |

**PQC readiness** is the number of post-quantum findings divided by the sum of post-quantum and quantum-vulnerable findings. Read it together with the blind spots of the same run: it describes only what the run could see.

## Reports

Console output is the summary: finding counts, the top quantum-vulnerable algorithms, and the next commands to run. Every mode writes the same report set to the output folder.

| File | Format | Purpose |
| --- | --- | --- |
| `findings.json` | JSON | The canonical findings. The other formats are derived from it. |
| `findings.csv` | CSV | Findings as a flat table. |
| `cbom.cdx.json` | CycloneDX 1.6 | Standard cryptographic bill of materials. |
| `evaluation.json` | JSON | (1.3) Assets with priority, replacement, and the readiness value. |
| `m2302-inventory.json` | JSON | Inventory shaped for OMB M-23-02 reporting. |
| `executive-summary.txt` | Text | Plain-language summary for non-technical readers. |
| `workbook-discovery-findings.csv` | CSV | Paste-in match for the "Discovery Findings" sheet of `Light_Rider_CBOM_Template_Updated.xlsx`. |
| `workbook-scanning-log.csv` | CSV | Paste-in match for the "Scanning Log" sheet of the same workbook. |
| `qsearch-run.log` | Text | Run detail: duration, file counts, and what was skipped. |

## Why this maps to policy

Every current U.S. federal directive on the post-quantum transition, from OMB M-23-02 through Executive Order 14412, assumes an inventory step before migration can be prioritized or measured. The CycloneDX CBOM and `m2302-inventory.json` outputs are built to be handed directly to that reporting requirement. See [U.S. Quantum Policy](/pqc/policy).

## Next steps

- [Veloce Desktop](/pqc/desktop): the same discovery with a page to read the result.
- [SDK & CLI reference](/pqc/sdk-reference): `export_cbom()` and the full `veloce` and `qsearch` command surface.
- [Quickstart](/pqc/quickstart): install qSearch and run your first scan.
