# UltraTech-MD — NyxAPIs Integration Draft 3

**Status:** Research / planning only. No bot source code has been changed or approved for implementation.
**Repository:** `johntezali56/UltraTech-MD-backup-` (private)
**API base URL:** `https://apis.nyxtechs.net`
**Date:** 2026-12-11

## 1. Purpose

Record the NyxAPIs endpoints and response formats supplied and tested by the user, so they can be evaluated and integrated into UltraTech-MD one by one.

This is an endpoint inventory, not an implementation. Do not invent undocumented paths, parameters, HTTP methods, or response fields. Mark missing details as **unconfirmed** and ask the user for the endpoint's exact path or a working request before coding.

## 2. Authentication and limits shown by the API website

The website displayed a public starter key, `nyxapis`, and showed these authentication styles:

- Query parameter: `?apikey=nyxapis`
- Header: `x-api-key: nyxapis`

The site showed 84 requests used out of a limit of 300 at the time the user shared it. These figures may change.

**Security note:** `nyxapis` is a publicly displayed starter key, not a private production secret. Do not treat it as a secure personal key or hard-code it as the bot's only credential. Keep configurable API keys in environment/configuration, and make the provider replaceable.

## 3. Confirmed or user-demonstrated endpoints

### 3.1 Temporary mail

- **Path:** `/api/tools/tempmail`
- **Request example:** `GET /api/tools/tempmail?apikey=nyxapis&action=generate&key=example&id=example`
- **Observed parameters:** `apikey`, `action=generate`, `key`, `id`.
- **Response:** Not supplied yet.
- **Status:** Request shape supplied; successful response and exact parameter semantics still need confirmation.

### 3.2 Dictionary lookup

- **Path:** Unconfirmed.
- **Observed response fields:** `success`, `word`, `phonetic`, `audio`, `meanings[]`.
- Each meaning can contain `part_of_speech`, `definitions[]`, `synonyms[]`, and `antonyms[]`; definitions can contain `definition` and `example`.
- **Source field:** Example included a Wiktionary source URL.
- **Status:** Response sample supplied; exact request URL, parameters, and method are unconfirmed.

### 3.3 JavaScript obfuscator

- **Path:** Unconfirmed; the user labelled the example `.jsobfuscator`.
- **Observed response fields:** `success`, `original_length`, `obfuscated_length`, `obfuscated`, `variable_map_count`.
- **Status:** Response sample supplied; exact route, request parameter name, and method are unconfirmed.

### 3.4 Free Fire demo profile

- **Path:** Unconfirmed; the user labelled the example `.fakefreefire`.
- **Observed response fields:** `success`, `player`, `stats`, `badges[]`, `guild`, `note`, `creator`.
- Player sample fields: `uid`, `username`, `level`, `bp_level`, `character`, `pet`, `ranked_tier`.
- Stats sample fields: `kills`, `matches`, `wins`, `kd_ratio`, `win_rate`, `headshots`, `booyahs`.
- **Important:** The response explicitly says the data is generated fake data for entertainment only. Never present it as a real player's account or live game statistics.
- **Status:** Response sample supplied; exact route and request parameters are unconfirmed.

### 3.5 Country information

- **Path:** `/api/country-info`
- **Input shown:** Required country name; sample input was `Japan`.
- **Observed response fields:** `success`, `name`, `official_name`, `capital`, `region`, `subregion`, `population`, `area_km2`, `languages`, `currencies`.
- **Status:** Exact path and sample response supplied. The remainder of the currency object was truncated in the user's message.

### 3.6 GitHub repository search

- **Path:** Unconfirmed.
- **Sample query:** `node.js api`.
- **Observed response fields:** `success`, `query`, `count`, `total`, `results[]`.
- Result sample fields: `name`, `full_name`, `description`, `owner`, `stars`, `forks`, `language`, `license`, `updated`, `url`.
- **Status:** Response sample supplied; exact route, method, and query parameter are unconfirmed.

## 4. Fun and text utilities

The following exact paths and GET methods were shown by the user.

| Proposed bot command | Method and path | Inputs | Main response fields |
|---|---|---|---|
| `.8ball <question>` | `GET /api/fun/8ball` | Optional question | `success`, `question`, `answer`, `type` |
| `.pickup` | `GET /api/fun/pickup-line` | None shown | `success`, `line`, `category` |
| `.wouldyourather` | `GET /api/fun/would-you-rather` | None shown | `success`, `option_a`, `option_b`, `question` |
| `.affirm` | `GET /api/fun/affirmation` | None shown | `success`, `affirmation`, `creator` |
| `.reverse <text>` | `GET /api/fun/reverse` | Required text | `success`, `original`, `reversed`, `creator` |
| `.binary <text>` | `GET /api/fun/binary` | Required text or binary; optional `action` (sample: `encode`) | `success`, `action`, `original`, `result`, `creator` |
| `.roast <name>` | `GET /api/fun/roast` | Optional name (sample: `Alex`) | `success`, `name`, `roast`, `note` |

All of the above were shown with HTTP 200 responses in the user's examples. The binary endpoint should be checked for its supported action values (including whether `decode` is accepted) before implementation.

## 5. Adult video search examples

These are adult-content search results, not YouTube results. Keep them separate from general video downloaders and from YouTube functionality.

### 5.1 XVideos search-style result

- **Exact endpoint path:** Unconfirmed.
- **Sample query:** `nature documentary`.
- **Observed response fields:** `success`, `query`, `title`, `thumbnail`, `video_url`, `quality`, `page_url`, `creator`, `powered_by`.
- **Sample provider:** NyxAPIs.
- **Note:** The sample returned an XVideos page and a direct MP4 URL. Direct media URLs may be temporary or signed; do not assume they remain valid.
- **Status:** Response sample supplied; exact route, method, and request parameter are unconfirmed.

### 5.2 RedTube search

- **Exact endpoint path:** Unconfirmed.
- **Sample query:** `stepmom`; sample page: `1`.
- **Observed response fields:** `success`, `query`, `page`, `count`, `total`, `results[]`, `creator`, `powered_by`.
- Each result sample contains `id`, `title`, `url`, `thumbnail`, `duration`, `views`, and `rating`.
- The supplied example reported `count: 20` and `total: 429`.
- **Status:** Response sample supplied; exact route, method, and pagination parameter names are unconfirmed.

**Adult-content safeguards for any future implementation:** make these commands opt-in and age-restricted, keep them out of the default general menu, and do not return adult results to users who have not enabled the feature. Respect the source site's terms and applicable law.

## 6. YouTube support — not confirmed

None of the examples supplied so far demonstrates a YouTube endpoint. The XVideos and RedTube examples must not be described or implemented as YouTube support.

Before adding YouTube, obtain and test a specific NyxAPIs endpoint that clearly returns YouTube results or media. Record search, metadata, and download capabilities separately.

## 7. Suggested provider organization

For planning, group the candidates as:

1. **Tools:** temporary mail, dictionary, JavaScript obfuscation, country information, GitHub search.
2. **Entertainment and text:** 8ball, pickup line, would-you-rather, affirmation, reverse, binary, roast.
3. **Game/demo data:** fake Free Fire profile (clearly labelled as generated demo data).
4. **Adult video search:** XVideos and RedTube (separate opt-in/age-restricted group).
5. **YouTube:** pending verification; no confirmed endpoint yet.

## 8. Integration workflow — one endpoint at a time

For each endpoint, before implementation:

1. Obtain the exact endpoint path and HTTP method.
2. Record required and optional query parameters or headers.
3. Test a successful request and capture the complete JSON response.
4. Check errors, missing fields, rate limits, and timeout behavior.
5. Decide the user-facing command and output format.
6. Review whether the feature belongs in the general menu, tools menu, or a restricted category.
7. Only implement after the user explicitly approves that endpoint.

Use a shared provider helper for base URL, authentication, request timeout, and error handling where appropriate. Do not duplicate API keys across command files. Do not make unverified endpoints live.

## 9. Change boundary

This draft and the associated planning prompt are documentation only. No application source code, command handlers, menus, runtime behavior, or deployment configuration is authorized to change by this draft. Continue endpoint discovery one by one with the user.
