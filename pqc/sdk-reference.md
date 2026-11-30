---
title: SDK & CLI reference
---

# SDK & CLI reference

The Python SDK and command-line surface of the Veloce agent. All cryptographic operations execute inside the local agent. The Python package holds no cryptographic code, and private keys never leave the agent as anything but opaque handles.

<img src="/pqc-grid-vis-light.svg" class="light-only" alt="PQC grid visualization">
<img src="/pqc-grid-vis-dark.svg" class="dark-only" alt="PQC grid visualization">

Items marked **1.3** arrive with the next release.

## Python SDK

```python
import veloce
```

### Session and status

| Function | Description |
| --- | --- |
| `veloce.initialize(socket_path=None)` | Connect to the local Veloce agent. Call before any other function. |
| `veloce.health()` | Agent state, approved mode, and entropy health. |
| `veloce.version()` | Component versions and the FIPS certificate. |
| `veloce.banner()` | Version and build information as text. |
| `veloce.validation_status()` | Per-item validation status: FIPS module, entropy source, PQC provider, operating environment. |
| `veloce.approved_mode_status()` | Whether the agent is in approved mode, and why not if it is not. |
| `veloce.run_fips_self_tests()` | Run the module, entropy, and post-quantum self-tests. |

### Post-quantum operations

| Function | Description |
| --- | --- |
| `veloce.mlkem_generate_keypair()` | Generate an ML-KEM-768 key pair. Returns a public key and an opaque private-key handle. |
| `veloce.mlkem_encapsulate(public_key)` | Encapsulate against a public key. Returns `(ciphertext, shared_secret)`. |
| `veloce.mlkem_decapsulate(private_key_handle, ciphertext)` | Decapsulate with a private-key handle. Returns the shared secret. |
| `veloce.mldsa_generate_keypair()` | Generate an ML-DSA-65 key pair. Returns a public key and an opaque private-key handle. |
| `veloce.mldsa_sign(private_key_handle, message)` | Sign a message. Returns the signature. |
| `veloce.mldsa_verify(public_key, message, signature)` | Verify a signature. Returns a boolean. |
| `veloce.release_key(private_key_handle)` | Erase a private key held by the agent. |

### Inventory, providers, and entropy

| Function | Description |
| --- | --- |
| `veloce.export_cbom(format, path)` | Export the agent's cryptographic bill of materials. `format` is `"records"` or `"cyclonedx"`. |
| `veloce.list_crypto_providers()` | The FIPS module and the PQC provider, with their recorded hashes. |
| `veloce.list_entropy_providers()` | The seed source and the cloud entropy state. |
| `veloce.list_policy_profiles()` | Available policy profiles. |
| `veloce.set_ems_mode(enabled)` | Turn the connection to the Light Rider entropy service on or off. |
| `veloce.set_entropy_mixin(enabled)` | Turn the cloud entropy mix-in on or off. Requires the connection to be on. |
| `veloce.generate_diagnostic_bundle(path=None)` | Write a redacted diagnostic bundle. |

Set the `VELOCE_SOCKET` environment variable to point the SDK at a non-default agent socket.

## CLI (`veloce`)

Add `--json` before a command for machine-readable output.

| Command | Description |
| --- | --- |
| `veloce status` | Agent health. |
| `veloce version` | Component versions. |
| `veloce validation` | Per-item validation status. |
| `veloce self-test` | Run the FIPS, entropy, and post-quantum self-tests. |
| `veloce providers` | Crypto providers. |
| `veloce entropy` | Entropy providers, including the cloud entropy state. |
| `veloce ems on\|off` | Turn the connection to the Light Rider entropy service on or off. |
| `veloce mixin on\|off` | Turn the cloud entropy mix-in on or off. |
| `veloce policies` | Policy profiles. |
| `veloce cbom [cyclonedx]` | Export the CBOM. |
| `veloce diag` | Write a redacted diagnostic bundle. |
| `veloce scan <path>` | Run a qSearch source scan. |
| `veloce system-scan` | Inventory the cryptography on this host. |
| `veloce kex-demo` | **1.3.** ML-KEM-768 exchange with both parties on this computer. Prints sizes, timings, and fingerprints. |
| `veloce kex-offer` | **1.3.** Two computers, starting party: create a key pair and print the public-key message. |
| `veloce kex-respond <message>` | **1.3.** Responding party: print the ciphertext message and the confirmation code. |
| `veloce kex-finish <handle> <message>` | **1.3.** Starting party: derive the secret and print the confirmation code. |
| `veloce kex-cancel <handle>` | **1.3.** Release an unused key pair. |

See [Key exchange between two computers](/pqc/key-exchange) for the `kex-` commands in use.

## CLI (`qsearch`)

| Command | Description |
| --- | --- |
| `qsearch scan <path> --out <dir>` | Scan a source tree for cryptographic patterns and PEM certificates. |
| `qsearch system --out <dir>` | Inventory the cryptography present on the host. |
| `qsearch auto [--root <dir>]... [--no-system] --out <dir>` | **1.3.** Host inventory and the named folders in one report. |

See [Cryptographic discovery](/pqc/discovery) for the report formats.

## Underlying cryptography

- **Classical algorithms and random generator:** wolfCrypt v5.2.1, FIPS 140-3 certificate #4718.
- **Post-quantum:** ML-KEM-768 and ML-DSA-65, provided beside the FIPS boundary in the same agent.
- **Seed source:** the processor's hardware entropy instruction (RDSEED) with SP 800-90B health tests. The agent fails closed when the source is unavailable.

See the [validation statement](/pqc/introduction#validation-statement) before making a compliance claim.

Native C integration against the same libraries is possible for bring-up work, but the agent is the supported path for key custody, fail-closed entropy, and CBOM generation.

## Next steps

- [Quickstart](/pqc/quickstart): install the agent and run these calls end to end.
- [Cryptographic discovery](/pqc/discovery): what `export_cbom()` and the `qsearch` commands produce.
