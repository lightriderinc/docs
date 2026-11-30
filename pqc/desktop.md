---
title: Veloce Desktop
---

# Veloce Desktop

Veloce Desktop is the application for people who want the result without the command line. It has three pages: **Dashboard**, **qSearch**, and **Key exchange**.

::: info Version
This page describes Veloce Desktop 1.3. Release 1.2.0 on the releases page has an earlier interface.
:::

## How it runs

Veloce Desktop starts a small service on your computer and shows its page in its own window. On Windows the window is drawn by Microsoft Edge; on macOS and Linux by Google Chrome or Microsoft Edge. Without one of those, the page opens as a tab of your default browser.

- The service listens on `127.0.0.1` only. Nothing is reachable from the network.
- Scans run on your computer. Scanned content never leaves it.
- The only outbound requests are the API key check and, if you turn it on, cloud entropy.

Click **Quit Veloce** in the sidebar to stop it.

## Dashboard

The dashboard answers one question: is the cryptographic module on this computer working?

| Item | Meaning |
| --- | --- |
| Status line | `FIPS mode is on`, `FIPS mode is off`, or `Veloce agent is not running`. |
| FIPS module | The module version and certificate. `Verified` means the library hash matched before loading and the self-tests passed. |
| Entropy | `Healthy` means the seed source health tests are passing. |
| Post-quantum algorithms | `Ready` means the ML-KEM-768 and ML-DSA-65 self-test passed. |
| Operating environment | The system this computer runs. Compare it with the tested configurations of certificate #4718. This row is never marked as passed. |
| Cloud entropy | A switch. See [Cloud entropy](#cloud-entropy). |

**Run self-tests** repeats the module, entropy, and post-quantum self-tests on demand. **Details** holds the library file name, its SHA-256, and the last self-test result.

The dashboard needs the Veloce agent. The Windows and macOS downloads contain no agent, so the status line reads `Veloce agent is not running`. That is expected and not an error.

## qSearch

### API key

qSearch is enabled with a Light Rider API key. Create one on the [Developers page](https://entropy.lightriderinc.com/developers); it starts with `lr_live_`. A key from the entropy service dashboard at `ems.lightriderinc.com` is accepted as well.

Paste the key on the qSearch page and click **Activate**.

- The key is checked with Light Rider when you activate it, then once a day. For an `lr_live_` key the check draws no entropy and spends no credits.
- The key is stored on this computer, in your user profile.
- If the computer is offline, a key that was valid stays usable for 30 days.
- **Remove key** deletes it and locks qSearch.

### Automatic discovery

With a key active, discovery starts when the application opens and repeats daily while it runs. It covers the computer itself (installed cryptographic libraries, system policy, certificate stores) and every folder you add with **Add folder**. **Scan now** starts a run on demand.

### Reading the result

| Element | Meaning |
| --- | --- |
| PQC readiness | The share of findings that already use post-quantum algorithms. |
| Quantum-vulnerable | Findings that a quantum computer could break. |
| Migrate first (P1) | Vulnerable assets that protect confidentiality. |
| PQC-ready | Findings that already use ML-KEM or ML-DSA. |
| Cryptographic assets (CBOM) | One row per algorithm, library, certificate, or key, with its priority, where it was seen, and what to replace it with. |
| Not covered | Shown only when the run could not read something. Nothing is guessed. |
| All findings | Every individual finding with its file and line. |

Priorities:

| Priority | Rule |
| --- | --- |
| **P1** | Quantum-vulnerable, high risk, and it protects confidentiality: key establishment, encrypted connections, or stored key material. Traffic recorded today can be decrypted later. |
| **P2** | Quantum-vulnerable, high risk, any other use: signatures and authentication. |
| **P3** | Quantum-vulnerable, medium risk: legacy algorithms and items that need review. |

**Open report folder** opens `Documents/Veloce Reports/automatic`, which holds the same result as files. See [Cryptographic discovery](/pqc/discovery#reports).

## Key exchange

This page runs one ML-KEM-768 key exchange between this computer and a second computer that also runs Veloce Desktop. It needs the agent on both. See [Key exchange between two computers](/pqc/key-exchange).

## Cloud entropy

The **Cloud entropy** switch on the dashboard lets the agent mix signed randomness from the Light Rider entropy service into its random generator, as an input in addition to the hardware source.

- Off by default. While off, the agent makes no network connection.
- Each packet is signature-checked against the pinned service key before use.
- It adds no credited entropy and does not change the validation statement.
- If the service cannot be reached, the state line reports the problem and local cryptography continues.

The state line under the switch reads `Connecting`, `Connected, last packet <n> s ago`, or `Problem: ...`.

Cloud entropy needs the agent and a key from the entropy service at `ems.lightriderinc.com`. When the agent is started from the Linux release, give it the key at start:

```bash
VELOCE_EMS_API_KEY="lr_your_key" bin/veloce-fire-up
```

## Next steps

- [Cryptographic discovery](/pqc/discovery): scan modes and report formats.
- [Key exchange between two computers](/pqc/key-exchange): the step-by-step exchange.
- [Quickstart](/pqc/quickstart): installation.
