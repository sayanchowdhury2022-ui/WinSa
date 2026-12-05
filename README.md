# WinSa

**Personal archive and diary · PRIMEX Studio**

[Open WinSa](https://winsa.chowdhurysayan2026.chatgpt.site)

[Web source v10 (.zip)](winsa-v10-source.zip) · [What’s included and how to run the checks](SOURCE-RELEASE.md)

WinSa brings notes, documents, and timeline entries into an account-protected personal vault. Sign in with your own ChatGPT account to set up your archive. The public link opens the application, not a shared vault.

## Design decisions

| Problem | Design response |
| :--- | :--- |
| A list can reveal more than is needed to identify a record. | Optional private previews limit what appears in the list. Sensitive categories are excluded from automatic timeline display. |
| A vault can be left open on an unattended device. | The inactivity setting can return the app to its lock screen. |
| Opening a backup should not immediately replace existing records. | The workflow separates encrypted backup from the explicit restore action. |

## Evaluation and scope

Use sample records and a strong, unique passphrase when evaluating the hosted application. WinSa has not undergone an independent security audit. The design case study is browsable here. The v10 source ZIP separately includes the vault implementation. It contains no vault contents, credentials, or live deployment bindings.
