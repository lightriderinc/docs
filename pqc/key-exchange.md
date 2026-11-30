---
title: Key exchange between two computers
---

# Key exchange between two computers

Run one ML-KEM-768 (FIPS 203) key exchange between two computers with Veloce Desktop. Both computers end with the same 32-byte secret.

::: info Version
This page describes Veloce Desktop 1.3.
:::

## How it works

Each computer plays one party. Two text messages move between them, and you carry them yourself: chat, email, a shared folder, or a USB drive.

| Step | Starting computer | Responding computer |
| --- | --- | --- |
| 1 | Creates a key pair and sends the **public-key message**. | |
| 2 | | Creates the secret and sends back the **ciphertext message**. |
| 3 | Derives the same secret. | |
| 4 | Shows a confirmation code. | Shows a confirmation code. |

## Run the exchange

Open the **Key exchange** page on both computers.

1. **Starting computer:** select **Start** and click **Create key pair**.
2. Click **Copy** and send the text to the other computer, or click **Save file** and deliver `veloce-public-key.txt`.
3. **Responding computer:** select **Respond**. Paste the text into box 1, or click **Open file**. Click **Create reply**.
4. Click **Copy** or **Save file** (`veloce-ciphertext.txt`) and send it back.
5. **Starting computer:** paste the text into box 2, or click **Open file**. Click **Derive secret**.
6. **Compare the confirmation codes** on the two screens, for example `B69B-996A-B8D3`.

Equal codes confirm that both computers hold the same secret. If the codes differ, run the exchange again.

## Messages you may see

| Message | Action |
| --- | --- |
| `The message is incomplete or was altered; copy it again.` | Copy the whole text again. |
| `A ciphertext message is expected here.` | Paste the reply from the other computer into this box. |
| `This text is not a Veloce key-exchange message.` | Paste a message that begins with `VELOCE-KEX1`. |
| `The agent no longer holds this key pair. Create a new one.` | Click **Create key pair** and start again. |

Each key pair is used for one exchange.

## Next steps

- [Veloce Desktop](/pqc/desktop): the other pages of the application.
- [SDK & CLI reference](/pqc/sdk-reference): the same exchange on the command line.
