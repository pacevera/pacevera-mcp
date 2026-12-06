# Pacevera Privacy Policy

This file is the GitHub public mirror of the canonical policy:

`docs/privacy-policy.md` in the Pacevera source repository

Canonical URL: https://pacevera.com/privacy  
Version: 0.6.3-P0-1  
Effective date: 2026-12-06

The mirror must remain byte-for-byte synchronized with `docs/privacy-policy.md` in the source repository. Run:

```text
npm run check:public-policy-sync
```

The canonical policy is reproduced below.

---

# Pacevera Privacy Policy

**Version:** 0.6.3-P0-1  
**Effective date:** 2026-12-06  
**Canonical URL:** https://pacevera.com/privacy  
**GitHub mirror:** https://github.com/pacevera/pacevera-mcp/blob/main/PRIVACY.md

This policy describes the Pacevera public preview, the v0.6.3 local Google Health connector, the v0.6.3 local Garmin Personal API sync, the user-controlled AI-host remote path disclosed before release, and the planned Pacevera-operated remote deployment boundary. No Pacevera-operated remote service is available.

## Who is responsible

For the current public preview, the controller/operator is **Henry Yeh, an individual operator based in Taiwan**, operating under the Pacevera name. Pacevera is not a separate incorporated legal entity. For privacy questions or requests, contact **support@pacevera.com**. A registered service address and any successor legal entity will be published before a paid or production launch.

For the local desktop preview, Pacevera operates no server that receives your health data. You control the computer, files, backups, AI host, and operating-system services that may hold copies. For a future remote service, the controller/processor allocation, subprocessors, transfer safeguards, and DPA will be published before launch.

## What Pacevera does

Pacevera is a fitness decision-support engine. It normalizes activity and recovery evidence, computes derived fitness state, applies deterministic rules, and returns a decision such as keep, adjust, substitute, or defer. It is not a medical device and does not diagnose, treat, prevent, or clear a medical condition.

## Deployment modes

### Local desktop preview — v0.6.3, available in the connector release

The AI host sends a tool request over stdio. The bundle processes the supplied Evidence locally. When the user has not connected Google Health or saved a Garmin Personal API key, it does not fetch Apple Health, Google Health, Garmin, Strava, or other provider data. It does not send health Evidence to a Pacevera server or call an AI model of its own.

The local process may write:

- a hashed-identity continuity record under the configured local state directory;
- a SQLite store containing derived state, decision traces, confirmed plan changes, outcomes, and schema capacity for user context and health-related records. Released builds use `~/.pacevera/pacevera.sqlite` (or `PACEVERA_DB_PATH`). A later folder-bound build, not yet released, will keep the store in `.pacevera-records/pacevera.sqlite` inside your selected health-data folder, with continuity records in `.pacevera-records/athletes` and a local ownership binding. In that build, changing folders selects a separate history; earlier records stay where they are, and copying them requires explicit confirmation and never removes the original. An explicitly configured database path remains supported; and
- when the user asks the AI host to open the dashboard, a local page and a snapshot file (`today-brief.js`) in `~/.pacevera`, readable only by the user's operating-system account. The snapshot holds what the page shows: today's decision, its reason, confidence and signal coverage, derived state scores, record counts and date range per source, the selected folder's path, this week's plan, confirmed records and previewed changes, and the seven daily values and two weekly totals drawn in the weekly-trends chart (steps, sleep, HRV, resting heart rate, training load and exercise time). It holds no original records, record identifiers or reading timestamps. It is rewritten each time the dashboard is opened and is deleted by removing the files.

The local SQLite store is opened through `node:sqlite` and is durable user-controlled state.
Its current schema discloses these tables explicitly: `users`, `goals`, `preferences`,
`injuries`, `equipment`, `workouts`, `health_metrics`, `semantic_fitness_states`, `plans`,
`planned_workouts`, `decision_records`, `outcome_records`, and `change_records`. These tables contain user
context, constraints, planned and completed workouts, health-related metrics, derived
fitness state, decision traces, confirmed plan changes, and reported outcomes as applicable. `change_records`
keeps the decision, the session before and after, the reason, coverage, confidence, limits, the entry point,
the name and version the AI host reports for itself, and the confirmation time; it names sources and time
windows and copies no readings. They do not turn the
hosted service into a health-data store. The user controls export and deletion of these
local records, including operating-system backups and other copies outside Pacevera.

Three further tables are defined in the repository's migrations but are **not created by
any shipped release**: `connector_accounts` (connector authorization state and scope),
`raw_provider_events` (raw provider payloads), and `normalized_events` (normalized
events). The shipped desktop engine creates only the thirteen tables listed above. These
three are disclosed here in advance so that the release which first creates them cannot
do so silently; until then, no Pacevera release writes a raw provider payload to disk.

These records remain on the user-controlled device until the owner exports or deletes them. Host conversations, imported files, operating-system backups, and copies held by the AI host or providers are outside Pacevera's control and must be deleted where they live.

### B — local Google Health connector — v0.6.3

The user authorizes Google in their own browser. The same-device path uses a one-shot loopback callback on `127.0.0.1`, calls only `accounts.google.com`, `oauth2.googleapis.com`, and `health.googleapis.com`, normalizes the response into Evidence before anything is written, and keeps the provider grant, encrypted token vault, normalized evidence, and local derived records on the user's device. The Google Health response itself is not written to disk: it is normalized in memory and only the resulting evidence is stored, in a folder that therefore holds nothing but files Pacevera wrote. Files the user placed in that folder themselves are read but never rewritten or deleted by Pacevera. The optional QR-assisted path uses an authorization-only Pacevera relay to let a phone complete the same Google consent: that relay handles only a short-lived transaction, OAuth state, and authorization code until the local client claims it. It does not receive Evidence, raw Google Health responses, health fields, access or refresh tokens, or the PKCE verifier; token exchange remains on the user's computer. Relay transactions are memory-only, TTL-bounded, deleted after claim/denial/expiry/restart, and excluded from request-body and query logging.

Both entrances are offered at the same time and the user chooses: a link this computer opens in its own browser, and, in releases that include it, a QR code for a phone. The browser link uses the loopback callback and has no Pacevera-operated server anywhere in its path. The QR code uses the authorization-only relay described above. Completing either one finishes the connection and cancels the other, and a relay that is unavailable costs only the QR convenience.

The refresh token is held in an encrypted vault on the user's device, and that vault's key is held by the operating system's own credential store — Keychain on macOS, the Secret Service on Linux, Credential Manager on Windows. Reaching those stores requires Pacevera to run the operating system's credential tool as a short, fixed command with no caller-supplied arguments. This happens only during connect, sync, and disconnect; it exchanges only the vault key; and neither the key nor any health Evidence is written to a log or leaves the machine. A release without the Google connector cannot start a process at all, which is checkable in the shipped file.

Disconnecting is offered in the product, not only at Google. It revokes the grant at Google, deletes the stored credential, deletes the evidence previous syncs wrote, and clears the derived Google records from the local store. Two things it cannot do are stated rather than implied: files the user placed in the export folder themselves cannot be told apart from ones a sync wrote and are reported for the user to delete, and an installation running without the local store is told so rather than being told records were cleared. Host conversations, provider copies, and operating-system backups remain outside Pacevera's control.

The connector release carries two Google OAuth client registrations, because the two entrances require different ones, and each carries its client secret. For the browser/loopback client this is Google's documented model for an installed application, where the secret is expressly not treated as confidential. Google gives no such assurance for the QR client, so Pacevera states it plainly: that secret is readable by anyone who downloads the release and must be assumed public. It is not what protects the connection. Every authorization uses a fresh PKCE verifier that never leaves the user's computer, and the QR client accepts exactly one redirect address, so a copy of the secret cannot send an authorization anywhere else. The risk it does carry is that someone could use these identifiers to present a Google consent screen bearing Pacevera's name; start a connection only from Pacevera itself.

The connector requests only read scopes required for activity/fitness, sleep, resting heart rate, and HRV. Access and refresh tokens are not returned to the AI host or written to logs. Disconnect, provider revoke, unlink, local deletion, export, and failed-sync behavior are covered by the local connector contract and tests.

Pacevera's use and transfer of information received from Google APIs to any other app will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Google Health data is used only to provide the training-decision features the user asked for; it is not sold, not used for advertising, not used to train any model, and not transferred to anyone except at the user's direction or as required by law. No human reads it: it is fetched by the user's own machine, normalized there, and stored in a folder the user chose.

### C — user-controlled AI-host remote path — disclosed before release

In releases that include this path, a mobile AI host controls its desktop host on the user's own computer, and that desktop host calls Pacevera locally over stdio. The computer must remain awake and online. Plan, continuity, outcomes, provider credentials, local files, and the Pacevera database remain in that user-controlled environment. Pacevera does not operate a server in this path and does not receive provider refresh tokens.

For ChatGPT mobile Remote, the path is phone → OpenAI Remote → ChatGPT/Codex on the user's computer → Pacevera local stdio → the user's local Evidence folder. Prompts, tool requests, tool answers, and any Evidence the AI host includes in them pass through OpenAI and are governed by the user's OpenAI account, workspace, and settings. They do not pass through Pacevera infrastructure. Other AI-host remote-control paths similarly remain governed by that host's operator and settings. This disclosure does not by itself mean a particular host, account, plan, or release supports the path; current availability and onboarding status are stated in the applicable release documentation.

A Pacevera-operated hosted remote service remains no-go; if introduced later, it requires a separate retention, logging, subprocessor, transfer, and deletion release gate.

If `hosted-remote` is later activated, this policy will be amended before launch to identify the authorization server, client-registration records, identifiers and any per-MAU activity records, subprocessors, international transfers, and retention/deletion periods for Evidence, logs, traces, queues, backups, and authorization records. That activation also requires a hosted DPIA and an independent remote-image/outbound release gate; the current no-go status must not be read as an available hosted service.

### D — local Garmin Personal API sync — v0.6.3

Only when the user creates a Garmin Connect Personal API key for their own account and saves it in the extension settings (which Claude Desktop keeps on the user's computer) or in the key file Garmin's own client uses does Pacevera contact Garmin. It calls only `personal.connectapi.garmin.com`, exchanges the key on the user's device for a 24-hour access token, and reads the user's own activities, daily summaries, sleep and HRV. For each run, Pacevera also downloads the watch's complete original activity file. The file can contain GPS coordinates and other activity details. Pacevera reads it in memory and decodes only time, heart rate and cadence. It does not decode GPS coordinates or write the original file or second-by-second readings to disk. The saved result includes whether the measurement was possible, the method and its version, and, when available, how far into the run the stop occurred and how long the watch kept recording after the stop. When there is a measurement, Pacevera also saves the heart rate near the stop, the heart rate about one minute later, and the difference. Each heart-rate reading can be up to two seconds from its target time. When you ask your AI assistant for a day's activity evidence, Pacevera can share that day's run name, start time, duration, measurement method and version, and either the heart-rate results or the reason a reading is unavailable. Your AI service processes those details according to its own policy and your settings. The key never enters the AI conversation or a tool result, is not written by Pacevera, and is not sent to Pacevera; the access token is held in memory only. Garmin's response is normalized into Evidence in memory, and only that Evidence is written, to `export_garmin_personal/normalized/` in the selected folder (directory 700, file 600). Names, profile images, GPS coordinates and place names in Garmin's activity records are not read into Evidence. The Garmin delete tool removes only that folder; Garmin exports the user placed in the folder themselves are untouched. To stop syncing, the user deletes the key on Garmin Connect Web and clears the extension setting.

### User-controlled private / Enterprise deployment — future

The user or organization controls the device, private network, NAS, or VPC. That operator controls retention, access, backups, deletion, provider credentials, DPA obligations, and data-subject request handling. A separate deployment policy and DPA are required.

## Data categories, purposes, and recipients

Depending on the deployment mode and the user's request, data may include:

- activity and workout history, training load, sleep, HRV, resting heart rate, heart-rate recovery after running, stress, and vendor assessments;
- goals, planned workouts, injuries, constraints, and the user's natural-language question;
- normalized Evidence, provenance, freshness, coverage, semantic fitness state, confidence, decision, rule basis, and reported outcome;
- local OAuth credentials for B, stored only in the user-controlled credential boundary; and
- operational metadata needed to provide or secure a future Pacevera-operated remote service, if one is ever launched.

Pacevera uses this information only to provide, secure, test, and improve the requested fitness decision service. It does not sell health data, use it for advertising, or use provider health data to train an AI model.

Recipients depend on the mode: the user's AI host and operating system in local mode; the authorized Google endpoint in B; Garmin's Personal API endpoint in D; and the user's AI host, authorized infrastructure providers, and documented subprocessors in C. Provider copies remain governed by the provider's own policy.

## AI host and provider boundaries

Claude, ChatGPT, and other AI hosts may select data, retain conversations, create prompts, and apply their own account, model, training, and deletion policies. Pacevera does not control those copies. Review the AI host's policy before sending health data.

Pacevera is not affiliated with, sponsored by, or a representative of Strava, Google, Apple, Garmin, Claude, ChatGPT, or any other provider. The Strava official MCP is a provider/host path; Pacevera does not copy the Strava connector or store Strava tokens.

## Retention, export, deletion, and withdrawal

Local records are retained until the user deletes them, unless a shorter product-specific period is stated. The user can export or delete owner-scoped local records and remove local files. Provider authorization must also be revoked at the provider; deleting a local token does not delete a provider's copy, and provider revocation does not automatically delete local files or AI-host conversations.

For a future remote service, the published policy will identify each application, log, trace, queue, backup, authorization-server, and subprocessor retention period and deletion route. No remote service is currently authorized to claim that this has been completed.

## Rights and requests

Where GDPR applies, users may have rights of access, rectification, erasure, restriction, portability, and objection, subject to applicable exceptions. Send requests to **support@pacevera.com** with enough information to identify the relevant deployment, without sending health data unnecessarily. Requests concerning an AI host, provider, operating-system backup, or user-controlled private deployment must be directed to that operator as well.

## Changes

The canonical policy is maintained in the Pacevera source repository at `docs/privacy-policy.md`. `PRIVACY.md` is a synchronized GitHub mirror, and `docs/privacy.html` is the website rendering. The version and effective date must be updated together; the policy-sync check must pass before release.
