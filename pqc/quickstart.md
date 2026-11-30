---
title: Quickstart
---

# Quickstart

Pick the path that matches what you want to do.

| Goal | Path |
| --- | --- |
| Scan a Windows or macOS computer and read the result in an app | [Veloce Desktop](#veloce-desktop-windows-and-macos) |
| Run the agent, the CLI, and the Python SDK | [Linux release](#linux-release-agent-cli-and-python-sdk) |
| Build from source | [Build from source](#build-from-source) |

Downloads are on the [Veloce releases page](https://github.com/lightriderinc/Veloce/releases). Each download has a `SHA256SUMS-<platform>.txt` file; verify it before you install.

::: info Versions
Release 1.2.0 is the current download. Items marked **1.3** on these pages arrive with the next release.
:::

## Veloce Desktop (Windows and macOS)

1. Download the installer for your system: the `.msi` (or the portable `.zip`) for Windows x86-64, or the `.dmg` for macOS.
2. Install and open Veloce. Current builds are not signed with a publisher certificate, so the system asks once for confirmation:
   - **Windows:** on the SmartScreen message choose **More info**, then **Run anyway**.
   - **macOS:** open **System Settings**, **Privacy & Security**, and click **Open Anyway** next to Veloce.
3. Open the **qSearch** page. In release 1.3, paste your Light Rider API key and click **Activate** (see [API key](/pqc/desktop#api-key)); discovery of the computer then starts by itself.
4. Use **Add folder** to include your project folders.
5. Read the result on the page, or click **Open report folder** for the report files.

The Windows and macOS downloads contain qSearch only. The **Dashboard** then reads `Veloce agent is not running` and the **Key exchange** page reads `Not available`. That is expected. For the agent, use the Linux release.

## Linux release (agent, CLI, and Python SDK)

The Linux x86-64 release is ready to run after extraction. It contains the agent, the CLI, qSearch, the FIPS module and the PQC provider as object code, and the Python SDK wheel. No compiler is needed.

```bash
sha256sum -c --ignore-missing SHA256SUMS-linux-x86_64.txt
tar -xzf veloce-<version>-linux-x86_64.tar.gz
cd veloce-<version>-linux-x86_64
bin/veloce-fire-up
```

`veloce-fire-up` writes its state to `~/.veloce`, starts the agent, and runs the status and self-test checks. A successful start prints `"approved_mode":true` and ends with `veloce-fire-up: running as PID ...`.

The Linux release can also be used inside WSL2 on Windows (Ubuntu 22.04 or later). That configuration is not part of Light Rider's test matrix.

If the processor or virtual machine does not expose RDSEED, the agent refuses to start. `VELOCE_ENTROPY_SOURCE=os-drbg bin/veloce-fire-up` selects operating system random output instead; the agent then reports that source with no security-strength claim.

### Use the CLI

```bash
bin/veloce status
bin/veloce validation
bin/veloce self-test
bin/veloce cbom cyclonedx
bin/veloce scan /path/to/codebase
```

### Use the Python SDK

The SDK is pure Python. No cryptographic code runs in your process; every call executes inside the local agent.

```bash
pip install veloce_pqc-*.whl
```

```python
import veloce

veloce.initialize()

kp = veloce.mlkem_generate_keypair()               # ML-KEM-768
ct, ss = veloce.mlkem_encapsulate(kp.public_key)
assert veloce.mlkem_decapsulate(kp.private_key_handle, ct) == ss

sk = veloce.mldsa_generate_keypair()               # ML-DSA-65
sig = veloce.mldsa_sign(sk.private_key_handle, b"msg")
assert veloce.mldsa_verify(sk.public_key, b"msg", sig)

veloce.export_cbom(format="cyclonedx", path="cbom.cdx.json")
```

Set `VELOCE_SOCKET` to point the SDK and the CLI at a non-default agent socket.

### Run qSearch directly

```bash
bin/qsearch scan /path/to/codebase --out qsearch-out
bin/qsearch system --out host-inventory
bin/qsearch auto --root /path/to/codebase --out discovery    # 1.3
```

See [Cryptographic discovery](/pqc/discovery) for what each mode covers and the reports it writes.

### Open the desktop interface

**1.3.** The Linux release also carries the desktop interface:

```bash
bin/veloce-desktop
```

It opens a window, or prints a local address to open in a browser. With the agent running, the dashboard shows live status and the key-exchange page is available.

### Stop

```bash
kill "$(cat "$HOME/.veloce/agent.pid")"
```

## Build from source

Building the FIPS module requires a wolfSSL commercial FIPS license and the licensed source bundle, which Light Rider does not distribute. Licensees build and test on Linux x86-64 with one command:

```bash
bash scripts/run_gates.sh
```

It builds the FIPS module, the PQC provider, the agent, qSearch, and the CLI, and runs the release gate battery. Expect `ALL GATES GREEN`. Everyone else should use the release downloads above.

## Next steps

- [Veloce Desktop](/pqc/desktop): the three pages in detail.
- [Cryptographic discovery](/pqc/discovery): scan modes, priorities, and report formats.
- [Key exchange between two computers](/pqc/key-exchange): run ML-KEM-768 between two machines.
- [SDK & CLI reference](/pqc/sdk-reference): every Python function and CLI command.
