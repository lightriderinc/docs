---
title: Key exchange between two computers
---

# Key exchange between two computers

This walkthrough runs one ML-KEM-768 (FIPS 203) key exchange between two computers. At the end both hold the same 32-byte secret, and that secret was never sent.

::: info Version
This page describes Veloce 1.3. It needs the Veloce agent on both computers, so it does not work with the Windows and macOS desktop downloads, which contain no agent.
:::

## How it works

Each computer runs its own Veloce agent and plays one party. The agents never connect to each other. Two short text messages move between the computers, and you carry them yourself: chat, email, a shared folder, or a USB drive.

| Step | Starting computer | Responding computer |
| --- | --- | --- |
| 1 | Creates a key pair. The private key stays in its agent. | |
| 2 | Sends the **public-key message**. | Receives it. |
| 3 | | Encapsulates against the public key. Gets the secret and a **ciphertext message**. |
| 4 | Receives the ciphertext message. | Sends it. |
| 5 | Decapsulates. Gets the same secret. The key pair is released. | |
| 6 | Shows a confirmation code. | Shows a confirmation code. |

Both messages are public. Reading them does not reveal the secret.

## Before you start

On each computer:

1. Start the agent and Veloce Desktop. On Linux, from the extracted release:

   ```bash
   bin/veloce-fire-up
   bin/veloce-desktop
   ```

2. Open the **Dashboard** and check that the status line reads `FIPS mode is on`.

## Run the exchange

Open the **Key exchange** page on both computers.

1. **Starting computer:** select **Start** and click **Create key pair**. Box 1 fills with one line that begins `VELOCE-KEX1.PK.`
2. Click **Copy** and send the text to the other computer, or click **Save file** and deliver `veloce-public-key.txt`.
3. **Responding computer:** select **Respond**. Paste the text into box 1, or click **Open file**. Click **Create reply**. Box 2 fills with one line that begins `VELOCE-KEX1.CT.` and a confirmation code appears.
4. Click **Copy** or **Save file** (`veloce-ciphertext.txt`) and send it back.
5. **Starting computer:** paste the text into box 2, or click **Open file**. Click **Derive secret**. A confirmation code appears.
6. **Compare the two codes.** They must be identical, for example `B69B-996A-B8D3` on both screens.

Line breaks or spaces added in transit, for example by an email client, do not matter.

## Why the code matters

ML-KEM establishes a secret. It does not tell you who is on the other side. If someone replaced a message in transit, both computers would still finish, but with different secrets.

The confirmation code is a short hash of the secret with a fixed label. Equal codes show that both computers hold the same secret and that neither message was replaced. Different codes mean the exchange failed: discard it and start again.

Compare the codes over a channel you trust, such as reading them aloud on a call.

## What you should see when something is wrong

| Situation | Result |
| --- | --- |
| The pasted text was cut off or altered | `The message is incomplete or was altered; copy it again.` |
| A public-key message was pasted where the reply belongs | `A ciphertext message is expected here.` |
| The text is not a Veloce message | `This text is not a Veloce key-exchange message.` |
| The reply belongs to an earlier key pair | Both computers show a code, and the codes differ. |
| The agent restarted between steps | `The agent no longer holds this key pair. Create a new one.` |

A key pair is used once. After **Derive secret**, create a new key pair for the next exchange.

## The same exchange on the command line

The page runs these commands. Each prints one JSON object.

```bash
# Starting computer
bin/veloce --json kex-offer
#   send the value of "message"; keep "private_key_handle" on this computer

# Responding computer
bin/veloce --json kex-respond 'VELOCE-KEX1.PK....'
#   send the value of "message" back; note "confirmation_code"

# Starting computer
bin/veloce --json kex-finish 'vlk-<handle>' 'VELOCE-KEX1.CT....'
#   "confirmation_code" must equal the responder's code
```

`veloce kex-cancel <handle>` releases a key pair that will not be used. `veloce --json kex-demo` runs both parties on one computer and prints sizes, timings, and fingerprints.

## Limits

- The exchange demonstrates the key encapsulation mechanism. It does not authenticate the parties, run a TLS handshake, or encrypt a payload.
- ML-KEM-768 runs outside the FIPS 140-3 boundary of certificate #4718.

## Next steps

- [Veloce Desktop](/pqc/desktop): the other pages of the application.
- [SDK & CLI reference](/pqc/sdk-reference): the ML-KEM functions and commands.
