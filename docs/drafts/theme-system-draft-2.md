# UltraTech-MD Theme System — Draft 2

**Status:** Planning draft only. No implementation approved.  
**Repository:** `johntezali56/UltraTech-MD`  
**Date:** 2026-12-11

## 1. Decisions

- **Selection model:** Components — users choose each theme component independently.
- **Customization:** Both — independent control of font, wrapper, separator, and layout.
- **Preference scope:** Individual — each WhatsApp user has their own saved preferences.
- **Additional features:** Preview, save, random, and share.
- **Implementation constraint:** Inspect and plan first. Do not edit application code until separately approved.

## 2. Theme component catalogue

The system is planned around four independently selectable component groups, with ten options in each group.

### Fonts (retain the existing ten)

1. Bold Serif
2. Italic Serif
3. Bold Italic
4. Gothic Bold
5. Negative Circle
6. Fullwidth
7. Subscript
8. Gothic Frame
9. Star Frame
10. Minimal

### Wrappers (proposed)

1. Premium Minimal
2. Cyberpunk Terminal
3. Executive Luxury
4. Compact Mobile
5. Technical System Log
6. Double-Line Frame
7. Neon Separator Frame
8. Matrix Grid
9. Elegant Unicode
10. Modern Dashboard

### Separators (proposed)

1. Classic Line
2. Neon Line
3. Double Line
4. Dotted Line
5. Star Divider
6. Diamond Divider
7. Minimal Dash
8. Matrix Divider
9. Wave Divider
10. Extended Unicode

### Layouts (proposed)

1. Classic Menu
2. Compact List
3. Dashboard
4. Numbered Sections
5. Technical Panel
6. Two-Level Categories
7. Boxed Sections
8. Minimal List
9. Detailed Command List
10. Hybrid Layout

With ten choices in each of four independent groups, the theoretical combination count is **10,000**.

## 3. Ten complete theme presets

Presets can provide convenient starting combinations while preserving component-level customization:

1. Royal Luxury
2. Cyber Neon
3. Minimal Pro
4. Hacker Matrix
5. Modern Glass
6. Gaming Rage
7. Galaxy
8. Gothic Elite
9. Industrial Tech
10. Emerald Classic

Presets should not replace the independently selectable component controls.

## 4. Proposed user commands

```text
.theme
.theme list
.theme font 4
.theme wrapper 7
.theme separator 2
.theme layout 3
.theme preview
.theme random
.theme random apply
.theme save <name>
.theme saved
.theme load <name>
.theme share <name>
.theme import <code>
.theme reset
```

Exact syntax and argument parsing should be finalized after inspecting the command handler.

## 5. Preference data model

Illustrative per-user preference record:

```json
{
  "userId": "normalized-whatsapp-jid",
  "theme": {
    "font": "boldserif",
    "wrapper": 7,
    "separator": 2,
    "layout": 3
  }
}
```

Preferences should be keyed by normalized WhatsApp JID, persist across restarts, and remain isolated per user. The existing PostgreSQL and JSON fallback approaches should be respected. The implementation should not overwrite global bot settings.

## 6. Proposed architecture

Illustrative structure only; exact paths must be verified before implementation:

```text
UltraCore/
├── libraries/
│   └── menuCommands.js          Existing
├── theme/
│   ├── themeEngine.js           Proposed
│   ├── fonts.js                 Proposed
│   ├── wrappers.js               Proposed
│   ├── separators.js             Proposed
│   ├── layouts.js                Proposed
│   ├── themePresets.js           Proposed
│   └── themeSharing.js           Proposed
├── database/
│   ├── config.js                 Existing
│   └── userThemeStore.js         Proposed
└── commands/
    └── theme command module      Proposed; exact location TBD
```

## 7. Repository inspection findings

The initial inspection reported:

- Repository: `johntezali56/UltraTech-MD`.
- Version noted during inspection: `v1.4.4`.
- Relevant existing code includes `UltraCore/libraries/menuCommands.js`, database configuration, command handling, and `package.json`.
- Existing formatting helpers include `transformMenuText()`, `getMenuFont()`, `getMenuStyle()`, and header/footer/title/command-list formatters.
- Ten font definitions and twelve menu-border styles already exist.
- `getMenuFont()` and `getMenuStyle()` currently read global settings via `getSettings()`; per-user theme preferences are not yet present.
- Database configuration supports PostgreSQL and a JSON fallback.
- `menuCommands.js` is heavily obfuscated. Avoid rewriting or deobfuscating it; prefer a separate readable theme module and a minimal integration point.
- Exact command registration and database schema initialization locations still require closer inspection.

These are preliminary findings from the planning inspection and should be revalidated immediately before implementation.

## 8. Compatibility and safety requirements

- Preserve the existing ten fonts and twelve menu-border styles.
- Do not change unrelated commands or behavior.
- Add no unnecessary dependencies.
- Keep the current appearance as the default until a user chooses a theme.
- Keep command names readable and easy to copy; do not decorate command identifiers.
- Check WhatsApp message-length limits and formatting behavior.
- Keep user preferences isolated and preserve global settings.
- Avoid broad edits to the obfuscated menu implementation.

## 9. Implementation sequence (not authorized yet)

1. Complete repository inspection, especially command registration and database initialization.
2. Confirm exact integration points and storage conventions.
3. Implement the independent theme engine and component catalogues.
4. Add per-user persistence with PostgreSQL and JSON fallback compatibility.
5. Add commands, preview, save/load, randomization, and sharing/import.
6. Test defaults, individual isolation, persistence, message formatting, and backward compatibility.
7. Review the diff before any merge or deployment.

**Approval gate:** This document records the plan only. Do not modify application source files, deploy, or merge until the user explicitly approves implementation.