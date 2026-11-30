---
title: Quickstart
---

# Quickstart

Install Veloce Desktop and run your first scan.

::: info Version
This guide describes Veloce Desktop 1.3. Release 1.2.0 is the current download.
:::

## 1. Download

Get the file for your system from the [Veloce releases page](https://github.com/lightriderinc/Veloce/releases).

| System | File |
| --- | --- |
| Windows 10 and 11, x86-64 | `veloce-<version>-windows-x86_64.msi` |
| macOS 13 or later | `veloce-<version>-macos-arm64.dmg` |
| Linux x86-64 | `veloce-<version>-linux-x86_64.tar.gz` |

Each file has a `SHA256SUMS-<platform>.txt` beside it for verification.

## 2. Install and open

**Windows.** Run the MSI and open **Veloce Desktop** from the Start menu. On the SmartScreen message choose **More info**, then **Run anyway**.

**macOS.** Open the DMG and drag Veloce to Applications. On first launch open **System Settings**, **Privacy & Security**, and click **Open Anyway** next to Veloce.

**Linux.** Extract the archive, start the agent, then start the application:

```bash
tar -xzf veloce-<version>-linux-x86_64.tar.gz
cd veloce-<version>-linux-x86_64
bin/veloce-fire-up
bin/veloce-desktop
```

## 3. Enter your API key

Open the **qSearch** page, paste your Light Rider API key, and click **Activate**. Create a key on the [Developers page](https://entropy.lightriderinc.com/developers).

## 4. Scan

Discovery of the computer starts as soon as the key is active. Click **Add folder** to include your project folders, and **Scan now** to run again.

## 5. Read the result

The qSearch page shows the assets found, their priority, and the recommended replacement. Click **Open report folder** for the report files.

## Next steps

- [Veloce Desktop](/pqc/desktop): every page explained.
- [Cryptographic discovery](/pqc/discovery): priorities and report formats.
- [Key exchange between two computers](/pqc/key-exchange): run ML-KEM-768 between two machines.
- [SDK & CLI reference](/pqc/sdk-reference): the command line and the Python SDK.
