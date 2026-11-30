---
title: What is Light Rider PQC?
---

# What is Light Rider PQC?

Light Rider PQC is the Veloce SDK. It finds where an organization's cryptography is vulnerable to a quantum computer, ranks what to migrate first, and provides FIPS 140-3 classical cryptography together with the NIST post-quantum algorithms that replace it.

## What is in Veloce

| Part | What it does |
| --- | --- |
| **qSearch** | Discovers cryptography in source code, certificates, and running hosts. Produces a CBOM (cryptographic bill of materials), a migration priority for every asset, and a recommended replacement. See [Cryptographic discovery](/pqc/discovery). |
| **Veloce agent** | A local service that runs the wolfCrypt FIPS 140-3 module (certificate #4718) with ML-KEM-768 and ML-DSA-65 beside it. Keys stay inside the agent. Reached from the Python SDK and the CLI. See [SDK & CLI reference](/pqc/sdk-reference). |
| **Veloce Desktop** | A desktop application with three pages: a status dashboard, qSearch, and an ML-KEM key exchange between two computers. See [Veloce Desktop](/pqc/desktop). |

## Key design points

- **Local by default.** Discovery and every cryptographic operation run on the host. With cloud entropy off, which is the default, Veloce sends no network traffic. The only exception is the API key check that enables qSearch in Veloce Desktop.
- **Key custody stays in the agent.** The Python SDK and the CLI contain no cryptographic code. Every operation runs inside the local agent over an authenticated local channel. Private keys never leave the agent; callers hold opaque handles.
- **Classical and post-quantum side by side.** ML-KEM-768 (key encapsulation, FIPS 203) and ML-DSA-65 (signatures, FIPS 204) are provided by a separate provider beside the FIPS 140-3 boundary. The validated module supplies the classical algorithms and the random generator.
- **Fail-closed randomness.** The agent seeds the FIPS random generator from the processor's hardware entropy instruction (RDSEED) and applies the SP 800-90B health tests to every block. If the source is missing or a health test fails, key generation and signing stop instead of degrading.
- **Optional cloud entropy.** The agent can mix signed randomness from the Light Rider entropy service into the random generator as an additional input. It is off by default, adds no credited entropy, and a cloud failure never stops local cryptography.

## Platforms

| Platform | qSearch | Agent, SDK, and CLI | Veloce Desktop |
| --- | --- | --- | --- |
| Linux x86-64 | Yes | Yes. Reference platform, shipped as a ready-to-run release. | Yes, started from the release with `bin/veloce-desktop`. |
| Windows 10 and 11, x86-64 | Yes | Not in the Windows download. | Yes. The download contains qSearch only. |
| macOS 13 or later | Yes | Not in the macOS download. | Yes. The download contains qSearch only. |

## Validation statement

Read this before making a compliance claim.

- The classical algorithms and the random generator come from wolfCrypt v5.2.1, CMVP certificate #4718. Compare your operating system and processor with the tested configurations listed on that certificate. Veloce never marks the operating environment as passed, because the software cannot establish it.
- ML-KEM-768 and ML-DSA-65 run **outside** the FIPS 140-3 boundary of certificate #4718.
- The certificate makes no entropy claim. Seed quality is established by the hardware source and the health tests described above, not by the certificate.
- No wolfCrypt certificate lists a macOS operating environment. A macOS runtime is for development and discovery and carries no validated-deployment claim.

## Access and licensing

Veloce releases are publicly downloadable under the Light Rider Inc license. Publicly downloadable does not mean open source: wolfSSL source and headers are never shipped, only compiled object code under the commercial agreement. qSearch in Veloce Desktop is enabled with a Light Rider API key.

## Next steps

- [Quickstart](/pqc/quickstart): install Veloce and run your first scan and your first ML-KEM and ML-DSA calls.
- [Veloce Desktop](/pqc/desktop): the dashboard, qSearch, and key-exchange pages.
- [Cryptographic discovery](/pqc/discovery): what qSearch finds, how it ranks it, and the reports it writes.
- [Key exchange between two computers](/pqc/key-exchange): a step-by-step ML-KEM-768 exchange.
- [SDK & CLI reference](/pqc/sdk-reference): the full Python and command-line surface.
- [U.S. Quantum Policy](/pqc/policy): the federal directives this SDK helps you meet.
