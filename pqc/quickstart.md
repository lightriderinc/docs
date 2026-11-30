---
title: Quickstart
---

# Quickstart

This page specifies the installation of Veloce Desktop and the execution of an initial discovery scan.

::: info Version
The procedure applies to Veloce Desktop 1.3. Release 1.2.0 is the current distribution.
:::

## 1. Distribution files

The files are published on the [Veloce releases page](https://github.com/lightriderinc/Veloce/releases). Each file is accompanied by a SHA-256 checksum list, `SHA256SUMS-<platform>.txt`.

| Operating system | File |
| --- | --- |
| Windows 10 and 11, x86-64 | `veloce-<version>-windows-x86_64.msi` |
| macOS 13 or later | `veloce-<version>-macos-arm64.dmg` |
| Linux x86-64 | `veloce-<version>-linux-x86_64.tar.gz` |

## 2. Installation

**Windows**

1. Execute the MSI installer.
2. Start **Veloce Desktop** from the Start menu.
3. At the SmartScreen prompt, select **More info**, then **Run anyway**.

**macOS**

1. Open the DMG and copy Veloce to Applications.
2. At first launch, open **System Settings**, **Privacy & Security**, and select **Open Anyway** for Veloce.

**Linux**

1. Extract the archive.
2. Start the agent, then the application:

```bash
tar -xzf veloce-<version>-linux-x86_64.tar.gz
cd veloce-<version>-linux-x86_64
bin/veloce-fire-up
bin/veloce-desktop
```

## 3. Activation

1. Obtain a Light Rider API key from the [Developers page](https://entropy.lightriderinc.com/developers).
2. Open the **qSearch** page, enter the key, and select **Activate**.

## 4. Discovery scan

Discovery of the host begins upon activation.

| Control | Effect |
| --- | --- |
| **Add folder** | Adds a directory to the scan scope. |
| **Scan now** | Initiates a scan. |

## 5. Results

The qSearch page lists each cryptographic asset with its priority and replacement algorithm. **Open report folder** opens the directory that contains the output artifacts.

## Related pages

- [Veloce Desktop](/pqc/desktop): specification of the three pages.
- [Cryptographic discovery](/pqc/discovery): scope, classification, and output artifacts.
- [Key exchange between two computers](/pqc/key-exchange): protocol and procedure.
- [SDK & CLI reference](/pqc/sdk-reference): command line and Python SDK.
