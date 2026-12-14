# TechAI Backup

Rollback snapshot of the existing, readable TechAI implementation in this private repository, captured before the SmartAI migration.

- Source repository: https://github.com/johntezali56/UltraTech-MD-backup-
- Source branch: main
- Backup folder: `techaibackup/`
- Purpose: preserve the previous TechAI command, runtime, Groq adapter, command deduplication guard, developer access helper, and package configuration for rollback/reference.

## Snapshot files

| Original project path | Source blob SHA |
|---|---|
| `UltraCore/features/ai/ultratechai.js` | `14133e0fda47366969fcba837a3602fd01be25fa` |
| `UltraCore/runtime-features/ultratechai.js` | `6bb3ce10d8e62a39e11275b52fa9109530c5a2d9` |
| `UltraCore/libraries/groqChat.js` | `619b98f25e2d6812785ef109a3f312643bbdf1fa` |
| `UltraCore/libraries/ultratechaiCommandGuard.js` | `a89541bbf852a6aaccd717b5560ba520c480c370` |
| `UltraCore/libraries/developerAccess.js` | `13c81710c1a054f749b9fbd14ec6d80ae1926993` |
| `package.json` | `57c6f3b2b656d22e57420cd0240aa29634472dc5` |

## Existing behavior preserved in this snapshot

- Developer-only `.techai on/off` control.
- Existing runtime conversation flow, history, and tool actions.
- Existing Groq model/key rotation adapter.
- Existing developer authorization and duplicate-command protection.

Shared project services (database/configuration, credentials loading, Baileys transport, and message helpers) remain in their original locations and are not duplicated here.

The uploaded SmartAI module contains a hardcoded provider credential. It is intentionally excluded from this backup. Revoke/rotate that credential and configure any replacement through the host environment.
