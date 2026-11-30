---
title: Veloce Desktop
---

# Veloce Desktop

Veloce Desktop comprises three pages: **Dashboard**, **qSearch**, and **Key exchange**. This page defines the indicators and controls of each.

::: info Version
The description applies to Veloce Desktop 1.3. Release 1.2.0 is the current distribution.
:::

## Dashboard

The dashboard reports the operational state of the cryptographic module on the host.

| Indicator | Definition |
| --- | --- |
| Status line | One of `FIPS mode is on`, `FIPS mode is off`, `Veloce agent is not running`. |
| FIPS module | `Verified`: the integrity check and the self-tests of the module have passed. |
| Entropy | `Healthy`: the entropy source passes the SP 800-90B health tests. |
| Post-quantum algorithms | `Ready`: the ML-KEM-768 and ML-DSA-65 self-tests have passed. |
| Operating environment | The operating system and processor of the host, for comparison with certificate #4718. |
| Cloud entropy | State of the cloud entropy input (see [Cloud entropy](#cloud-entropy)). |

| Control | Effect |
| --- | --- |
| **Run self-tests** | Repeats the module, entropy, and post-quantum self-tests. |
| **Details** | Displays the module file name, its SHA-256 digest, and the result of the most recent self-test. |

## qSearch

### Activation

qSearch is activated with a Light Rider API key, issued on the [Developers page](https://entropy.lightriderinc.com/developers). The key is validated at activation and once every 24 hours. Without network access, a validated key remains active for 30 days.

| Control | Effect |
| --- | --- |
| **Activate** | Validates and stores the key. |
| **Check now** | Repeats the validation. |
| **Remove key** | Deletes the key and deactivates qSearch. |

### Discovery

Discovery is executed at application start and every 24 hours thereafter. The scope comprises the host and all designated directories.

| Control | Effect |
| --- | --- |
| **Add folder** | Adds a directory to the scope. |
| **Scan now** | Initiates a scan. |
| **Open report folder** | Opens `Documents/Veloce Reports/automatic`. |

### Results

| Element | Definition |
| --- | --- |
| PQC readiness | Proportion of findings that use post-quantum algorithms (see [Cryptographic discovery](/pqc/discovery#readiness-metric)). |
| Quantum-vulnerable | Number of findings breakable by a CRQC. |
| Migrate first (P1) | Number of vulnerable assets that protect confidentiality. |
| PQC-ready | Number of findings that use ML-KEM or ML-DSA. |
| Cryptographic assets (CBOM) | One record per algorithm, library, certificate, or key: priority, occurrences, and replacement. |
| Not covered | Locations that the scan was unable to read. |
| All findings | Individual findings with file and line. |

### Priority classes

| Class | Definition |
| --- | --- |
| **P1** | Quantum-vulnerable assets that protect confidentiality: key establishment, encrypted connections, stored key material. |
| **P2** | Quantum-vulnerable signatures and authentication. |
| **P3** | Legacy algorithms and assets subject to review. |

## Key exchange

The page executes one ML-KEM-768 key encapsulation exchange between the host and a second host. The protocol and procedure are specified in [Key exchange between two computers](/pqc/key-exchange).

## Cloud entropy

The **Cloud entropy** switch enables an additional input to the random bit generator: signed random data from the Light Rider entropy service. The default state is off.

| State | Definition |
| --- | --- |
| `Connecting` | The first packet has been requested. |
| `Connected, last packet <n> s ago` | Packets are being received and verified. |
| `Problem: ...` | The service did not respond or rejected the key. |

## Related pages

- [Cryptographic discovery](/pqc/discovery): scope, classification, and output artifacts.
- [Key exchange between two computers](/pqc/key-exchange): protocol and procedure.
- [Quickstart](/pqc/quickstart): installation.
