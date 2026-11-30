---
title: Veloce Desktop
---

# Veloce Desktop

Veloce Desktop has three pages: **Dashboard**, **qSearch**, and **Key exchange**.

::: info Version
This page describes Veloce Desktop 1.3. Release 1.2.0 is the current download.
:::

## Dashboard

The dashboard shows whether the cryptographic module on this computer is working.

| Item | Meaning |
| --- | --- |
| Status line | `FIPS mode is on`, `FIPS mode is off`, or `Veloce agent is not running`. |
| FIPS module | `Verified`: the module passed its integrity check and self-tests. |
| Entropy | `Healthy`: the random source passes its health tests. |
| Post-quantum algorithms | `Ready`: ML-KEM-768 and ML-DSA-65 passed their self-test. |
| Operating environment | The system of this computer, to compare with certificate #4718. |
| Cloud entropy | A switch. See [Cloud entropy](#cloud-entropy). |

**Run self-tests** repeats the checks on demand. **Details** shows the module file, its SHA-256, and the last self-test result.

## qSearch

### API key

Paste your Light Rider API key and click **Activate**. Create a key on the [Developers page](https://entropy.lightriderinc.com/developers).

| Control | Action |
| --- | --- |
| **Check now** | Checks the key with Light Rider again. |
| **Remove key** | Deletes the key and locks qSearch. |

The key is checked once a day. Offline, an accepted key stays active for 30 days.

### Scan

Discovery starts when the application opens and repeats daily. It covers the computer and every folder you add.

| Control | Action |
| --- | --- |
| **Add folder** | Adds a project folder to every scan. |
| **Scan now** | Starts a scan immediately. |
| **Open report folder** | Opens `Documents/Veloce Reports/automatic`. |

### Result

| Element | Meaning |
| --- | --- |
| PQC readiness | The share of findings that already use post-quantum algorithms. |
| Quantum-vulnerable | Findings that a quantum computer can break. |
| Migrate first (P1) | Vulnerable assets that protect confidentiality. |
| PQC-ready | Findings that use ML-KEM or ML-DSA. |
| Cryptographic assets (CBOM) | One row per algorithm, library, certificate, or key: priority, where it was seen, and the replacement. |
| Not covered | Locations the scan could not read. |
| All findings | Every finding with its file and line. |

### Priority

| Priority | Meaning |
| --- | --- |
| **P1** | Protects confidentiality: key establishment, encrypted connections, stored keys. Migrate first. |
| **P2** | Signatures and authentication. |
| **P3** | Legacy algorithms and items to review. |

## Key exchange

Runs one ML-KEM-768 key exchange between this computer and a second computer. See [Key exchange between two computers](/pqc/key-exchange).

## Cloud entropy

The **Cloud entropy** switch on the dashboard adds signed randomness from the Light Rider entropy service to the random generator. It is off by default.

| State line | Meaning |
| --- | --- |
| `Connecting` | The first packet is being fetched. |
| `Connected, last packet <n> s ago` | Packets are arriving. |
| `Problem: ...` | The service did not answer or refused the key. |

## Next steps

- [Cryptographic discovery](/pqc/discovery): what is scanned and the report formats.
- [Key exchange between two computers](/pqc/key-exchange): the step-by-step exchange.
- [Quickstart](/pqc/quickstart): installation.
