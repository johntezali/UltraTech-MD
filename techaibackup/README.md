# TechAI Backup

Snapshot of the existing UltraTech-MD TechAI implementation before the SmartAI engine migration.

- Source repository: https://github.com/johntezali56/UltraTech-MD
- Source branch: main
- Backup repository: https://github.com/johntezali56/UltraTech-MD-backup-
- Backup purpose: preserve the previous TechAI command/runtime implementation for rollback and reference.
- No SmartAI code is included in this snapshot.
- Shared runtime dependencies such as the database configuration, settings module, credentials module, and message transport helpers remain in their original project locations.

## Snapshot files

| Original project path | Source blob SHA |
|---|---|
| `UltraCore/features/ai/ultratechai.js` | `7bdfa7a38e85d0445d36ea34270c97a17fea8e6a` |
| `UltraCore/runtime-features/ultratechai.js` | `8903f62811e5f4768f847eb56df8826933106f01` |
| `UltraCore/libraries/groqChat.js` | `03185772f430dee2de19c2948ac1d47d77b0227e` |
| `UltraCore/libraries/ultratechaiCommandGuard.js` | `e4b0067d1ff6db04d15c35adc488425a0b30b78f` |
| `UltraCore/libraries/developerAccess.js` | `c6c9a2de391c1594cbed44be200f5db9b86ffbc4` |
| `package.json` | `87ba1a853e7ddc597621976a32bcbd9f9c42600e` |

## Notes

The active TechAI command currently toggles the runtime feature. The runtime implementation contains the existing Groq-backed conversation flow and stores conversation turns through the project's database configuration. This backup preserves those files unchanged.

The uploaded SmartAI module contains a hardcoded provider credential. That credential is intentionally not copied into this backup or any repository commit. Revoke/rotate it and configure the replacement through the host environment.
