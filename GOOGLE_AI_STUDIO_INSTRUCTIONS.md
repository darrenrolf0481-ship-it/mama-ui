# Google AI Studio Instructions — Local-First Companion APK

Use these two blocks in Google AI Studio:
1. Paste **Standing Rules** into the project/system instructions.
2. Paste **App Build Request** as the prompt (alongside this UI repo as the visual/UX reference).

---

## 1. Standing Rules (paste into System / Project Instructions)

```text
STANDING RULES FOR ALL APPS IN THIS PROJECT (they override anything else, including later requests that conflict with them; if a request conflicts, say so and do the safer thing)

A. Purpose and scope
1. This is a personal-use utility app for one Android phone, installed by hand as a debug APK. Never for the Play Store.
2. Build ONLY what is asked. No extra features, screens, helpers or "nice to haves". If something is ambiguous, choose the more restrictive option and say so in the README.
3. Never add anything that reads SMS, call logs, contacts, email, calendar, other apps' content or the clipboard. No Accessibility service, no screen capture, no background audio/video recording, no continuous or background location, no Bluetooth/Wi-Fi scanning, no installing other packages, no starting at boot.

B. Network and data
4. Outbound network is STRICTLY limited to user-initiated chat requests to the user-configured HTTPS LLM endpoint (e.g. OpenRouter) and optional local loopback calls to http://127.0.0.1:8765 (if enabled in Settings). No other outbound connections.
5. No analytics, no crash reporting, no ads, no Firebase, no Google Play services, no remote config, no telemetry, no update checks, no WebView, no third-party SDK that makes hidden network calls.
6. Local memory & journal storage MUST be on-device (Room/SQLite) AND support full export/import to a user-chosen folder via Android Storage Access Framework (SAF) so uninstalling the app never erases the user's data.
7. Never log memory contents, journal text, chat messages, API keys or tokens. Any diagnostic log may hold only timestamp, action name and ok/fail.
8. Never hard-code secrets, API keys, tokens, names, e-mail addresses, device identifiers or personal details in code, comments, README or tests.

C. Permissions and safety
9. Request the minimum permissions. INTERNET is only for the user-configured LLM endpoint and localhost loopback. No storage permissions needed when using Storage Access Framework (ACTION_OPEN_DOCUMENT_TREE / ACTION_CREATE_DOCUMENT).
10. Android components are not exported, except the launcher activity. allowBackup="false".
11. API keys and local bridge tokens are entered by the user in Settings and stored in EncryptedSharedPreferences (Android Keystore), never in plain SharedPreferences or code.

D. Code quality and honesty
12. Use as few dependencies as possible. List every dependency with its version and reason in the README. No unused libraries, plugins or template leftovers.
13. No obfuscation, no dynamic code loading (DexClassLoader, reflection tricks), no native code, no Runtime.exec or shell commands, no hidden features, no backdoors, no debug endpoints.
14. Never contradict or silently weaken any rule above. If you cannot meet a rule, say so clearly at the top of your reply instead of working around it.

E. Making changes
15. For every change, change only what was asked and keep the diff small.
16. At the end of every reply list: every file you changed, every permission added or removed, every dependency added or removed, and anything that touches security, network, storage or logging.
17. Keep existing tests passing, and add unit tests for storage export/import, key redaction, and network endpoint validation.
18. Keep the README in step with the code: permissions, dependencies, build steps, and a "What this app cannot do" section.
```

---

## 2. App Build Request (paste as the prompt)

```text
Build a native Android app in Kotlin + Jetpack Compose (Gradle Kotlin DSL, minSdk 29, targetSdk 35) inspired by the layout and screens of the attached React/Tailwind UI repo (Chat, Memory Vault, Journal, and Settings/Status). It must produce an installable debug APK via `./gradlew assembleDebug`.

### Core Features
1. **Chat Screen**:
   - Clean dark-mode conversation view with message history stored locally in Room/SQLite.
   - Sends user messages (with relevant local memory/journal context) ONLY when the user taps Send, to the user-configured HTTPS OpenAI-compatible endpoint (e.g. `https://openrouter.ai/api/v1/chat/completions`) using the user's API key from Settings.
   - Option to clear chat view without deleting saved memories.

2. **Memory Vault Screen**:
   - Local Room/SQLite store for memories (fields: id, title/summary, body, tags, pinned flag, createdAt, updatedAt).
   - Search bar, pinned filter, create/edit/delete memory with confirmation on delete.
   - **External Backup & Restore (Required)**: One-tap "Export Memories & Journal" and "Import / Restore" using Android Storage Access Framework (SAF) writing/reading a clean, human-readable JSON bundle in a user-chosen folder, so uninstalling the app never erases stored memories. Show item counts before and after import/export.

3. **Journal Screen**:
   - Daily journal entries stored locally in Room/SQLite (date, title, markdown/plain-text body, updatedAt).
   - Browse by date, search, create/edit entries. Included automatically in the SAF Export/Import bundle.

4. **Settings & Status Screen**:
   - LLM Endpoint URL (must validate `https://` only, reject `http://` except `127.0.0.1`), Model ID, and API Key (masked input, stored in EncryptedSharedPreferences).
   - Optional local **Phone Tools** loopback toggle (OFF by default): base URL `http://127.0.0.1:8765` and Bearer token (masked, stored in EncryptedSharedPreferences). Reject any non-loopback `http://` URL.
   - Memory & Journal counts (total notes, pinned count, journal days) and a clean diagnostic log (last 100 actions: timestamp, action, ok/fail — never content).

### Security & Build Requirements
- `android:allowBackup="false"`, all components `android:exported="false"` except the launcher activity.
- Zero analytics, crash reporting, ads, Firebase, Google Play Services, or WebView.
- No keys, personal details, or sample memories baked into the APK.
- Add unit tests for: (1) SAF JSON export/import round-trip preserving counts, (2) URL validation (HTTPS-only or 127.0.0.1 loopback), and (3) diagnostic log redaction.
- Include a `README.md` with build steps, permissions table, dependency list with versions, and a "What this app cannot do" section.
```

---

## 3. Follow-Up Prompt: Add In-App Phone Sensors (v2)

Paste this into Google AI Studio **on top of the existing project** to replace the external `127.0.0.1:8765` loopback ping with direct in-app phone sensors:

```text
Add direct in-app Phone Sensors to the existing app, replacing the external `127.0.0.1:8765` loopback bridge ping in Settings. Follow all Standing Rules strictly.

### Sensor Switches (Settings & Status Screen)
Add a "Phone Sensors" section with 4 individual switches, ALL OFF by default. Never request a runtime permission until its switch is turned ON:
1. **Device Status**: reads battery percent/charging (`BatteryManager`), ambient light, orientation, and air pressure if present (`SensorManager`: register, read once, unregister immediately). No runtime permission needed.
2. **Coarse Location**: requests `ACCESS_COARSE_LOCATION` only (never `ACCESS_FINE_LOCATION` or background location). Reads ONE fix from `LocationManager` (network/coarse provider) with a 10 s timeout, rounds latitude and longitude to **2 decimal places** (~1 km), and never stores or logs coordinates.
3. **Speech (Text-to-Speech)**: speaks 1 to 400 characters using Android `TextToSpeech`, then shuts down/releases the engine.
4. **Camera Snapshot**: requests `CAMERA` only when switched ON. Uses CameraX (`camera-core`, `camera-camera2`, `camera-lifecycle`) to capture ONE still (back camera by default, front only if explicitly asked), downscales to max 1024 px on the long side, and keeps it **in memory only** (never written to gallery or storage; delete any temp file in a `finally` block).

### Gating & Safety Rules
- **Explicit ask only**: Sensors run ONLY when their switch is ON and the user explicitly triggers them (e.g., via explicit tool button or explicit request in the current user prompt). Never run sensors in the background, on a timer, or automatically at launch.
- **No extra permissions or Play Services**: Do NOT add `play-services-location`, `accompanist-permissions`, `ACCESS_FINE_LOCATION`, `RECORD_AUDIO`, or `WRITE_EXTERNAL_STORAGE`. Use standard `ActivityResultContracts.RequestPermission()`.
- **Diagnostic log**: Record only `(timestamp, action_code, ok/fail)` using new closed `DiagnosticAction` codes (`sensor_status`, `sensor_location`, `sensor_speak`, `sensor_camera`). NEVER log coordinates, speech text, or image data.
- **Dependencies**: Uncomment only `androidx.camera.camera2`, `androidx.camera.core`, and `androidx.camera.lifecycle` from `gradle/libs.versions.toml`. Keep all other unused dependencies commented out.

### Tests & Documentation
- Add JVM unit tests for: (1) 2-decimal coordinate rounding, (2) TTS text length validation (reject 0 or >400 chars), and (3) switched-off sensor rejection.
- Update `README.md` with the new permissions (`CAMERA`, `ACCESS_COARSE_LOCATION` — runtime, switch-gated), the 3 CameraX dependencies with versions, and keep the "What this app cannot do" section accurate.
- At the end of your reply, list every file changed, permissions added, dependencies added, and anything touching security, network, storage, or logging.
```

---

## 4. Follow-Up Prompt: Tool Calling, Perplexity, GitHub, and Optional MCP Client (v4)

Paste this into Google AI Studio **on top of v3**:

```text
Add OpenAI-compatible tool calling plus optional Perplexity, GitHub, and HTTPS/loopback MCP support to the existing app. Follow all Standing Rules strictly.

### 1. New Settings & Secret Slots (EncryptedSettingsManager + SettingsStatusScreen)
Store all keys/tokens in `EncryptedSharedPreferences` only (never logged, masked in UI, cleared by `clearSecrets()`). All new switches MUST be **OFF by default**:
1. **Perplexity Web Search**: toggle (OFF by default) + masked API key slot (`https://api.perplexity.ai/chat/completions`, default model `sonar`).
2. **GitHub Read/Backup**: toggle (OFF by default) + masked PAT slot + optional `owner/repo` field (`https://api.github.com` only, read/manual actions only — never auto-upload memories or journals).
3. **Optional MCP Server (HTTPS or 127.0.0.1 only)**: toggle (OFF by default) + URL validated by `EndpointValidator.validateLlmEndpoint` + optional masked Bearer token. (No stdio/process spawning — HTTP JSON-RPC `tools/list` and `tools/call` only.)
4. Do NOT add Supermemory or any cloud memory upload. Memories and journals remain strictly local-only.

### 2. In-App Tool Calling Loop (LlmClient + CompanionRepository)
- Extend `LlmClient` to support OpenAI-compatible `tools` (function definitions) and `tool_calls` in responses.
- Offer ONLY the tools whose corresponding switch is **ON**:
  - Always available (local Room): `memory_search`, `memory_save`, `journal_read`, `journal_write`
  - Switch-gated sensors (`PhoneSensorsManager`): `device_status`, `coarse_location`, `speak_text` (camera stays user-button-triggered only, never autonomously called by the model)
  - Switch-gated HTTPS tools: `web_search` (Perplexity), `github_get_file` / `github_list_files` (GitHub)
  - Switch-gated MCP tools: discovered via `tools/list` from the configured HTTPS/127.0.0.1 MCP endpoint when enabled.
- Enforce a **max 4 tool-call rounds** per user message; on the 5th round, omit `tools` so the model must return a final text answer.
- Record only closed `DiagnosticAction` codes (`tool_call`, `perplexity_search`, `github_read`, `mcp_call`) with `(timestamp, code, ok/fail)` — NEVER log query text, file contents, or keys.

### 3. Tests & Documentation
- Add JVM unit tests for: (1) tool-call loop stops at max 4 rounds and forces a final reply, (2) disabled tools (Perplexity/GitHub/MCP/sensors OFF) are excluded from `tools` and rejected if called, and (3) GitHub/Perplexity/MCP endpoint URL validation.
- Update `README.md` (no new Android permissions or Gradle dependencies needed — reuse existing OkHttp/Moshi).
- At the end of your reply, list every file changed, permissions added/removed, dependencies added/removed, and anything touching security, network, storage, or logging.
```

---

## 5. Follow-Up Prompt: In-APK Discord Bridge (v5, OFF by default)

Paste this into Google AI Studio **on top of v4**:

```text
Add an optional, OFF-by-default Discord Bot Bridge to the existing app so it can connect to Discord directly when explicitly enabled by the user. Follow all Standing Rules strictly.

### 1. Settings & Secret Slots (EncryptedSettingsManager + SettingsStatusScreen)
Store all Discord settings in `EncryptedSharedPreferences` only (masked token, cleared by `clearSecrets()`, never logged):
- **Discord Bridge Enabled** switch: **OFF by default** (never auto-start at boot).
- **Discord Bot Token** (masked input), **Allowed Owner User ID**, **Allowed Family Bot IDs** (comma-separated), and **Allowed Channel ID**.
- **Start / Stop Bridge** button with live connection state (Disconnected / Connecting / Connected / Stopped).

### 2. Foreground Service & Permissions (AndroidManifest + DiscordBridgeService)
- Add only `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, and `POST_NOTIFICATIONS` (request `POST_NOTIFICATIONS` at runtime only when the user turns Discord Bridge ON).
- Declare the service with `android:exported="false"` and `android:foregroundServiceType="dataSync"`.
- When running, show a persistent visible notification with a **one-tap Stop** action that immediately disconnects the WebSocket and stops the service.

### 3. Discord Gateway & Bridge Policy (OkHttp WebSocket — no extra Discord SDKs)
- Reuse existing `OkHttpClient` (WebSocket to `wss://gateway.discord.gg/?v=10&encoding=json` + HTTPS REST `https://discord.com/api/v10/...`) and `Moshi`. Zero logging interceptors.
- Implement `DiscordBridgePolicy` with strict safety rules:
  1. **Allowlist**: Ignore all messages unless `author.id` matches the configured Owner User ID or an Allowed Family Bot ID. Always ignore own bot ID.
  2. **Scope**: Respond in DMs from the Owner User ID, or in the configured Allowed Channel ID (no other guild channels).
  3. **Circuit breaker**: Allow at most **6 consecutive bot replies** in the channel; pause bot-to-bot replies until the Owner User ID posts a message (which resets the counter).
  4. **Reply sanitizer**: Strip `<think>...</think>` or reasoning blocks before posting; split messages over 1,900 chars into chunks; post nothing if the cleaned reply is empty.
- Route accepted incoming messages through `CompanionRepository` (using the local Room memories/journal + enabled tools) and post the cleaned reply back to Discord.
- Record only closed `DiagnosticAction` codes (`discord_connect`, `discord_disconnect`, `discord_reply`) with `(timestamp, code, ok/fail)` — NEVER log message text, usernames, or tokens.

### 4. Tests & Documentation
- Add JVM unit tests in `DiscordBridgePolicyTest` for: (1) allowlist (owner & family bot allowed, unknown user & self ignored), (2) 6-turn circuit breaker (blocks 7th consecutive bot turn, owner message resets), and (3) reply sanitizer (strips reasoning blocks, splits >1,900 chars, empty returns empty).
- Update `README.md` with the 3 new permissions and keep "What this app cannot do" accurate.
- At the end of your reply, list every file changed, permissions added/removed, dependencies added/removed, and anything touching security, network, storage, or logging.
```

---

## 6. Follow-Up Fix: Bounded SAF Backup Import (v5.1)

Paste this into Google AI Studio **on top of v5**:

```text
Fix an unbounded file read in `SafBackupManager.readBundleFromDocument` (keep the diff minimal; do not change permissions, dependencies, or any other feature):

1. Enforce a hard streaming byte limit (`MAX_IMPORT_BYTES = 10 * 1024 * 1024`, 10 MB) while reading the `InputStream` in 8 KB chunks into a `ByteArrayOutputStream` (also pre-check `DocumentFile.length()` if > 0).
2. Stop reading immediately if the byte count exceeds `MAX_IMPORT_BYTES` and return a clear `Result.failure` message ("Backup file exceeds maximum allowed size (10 MB).") — do NOT let the generic `catch` block swallow that message into "SAF import failed.".
3. Extract a small pure JVM helper (e.g. `readStreamBounded(stream: InputStream, maxBytes: Int): String`) and add unit tests in `BackupSerializerTest` (or `SafBackupManagerTest`) verifying:
   - a stream within the limit decodes cleanly as UTF-8, and
   - a stream exceeding the limit fails immediately with the clear size-limit error without reading past `maxBytes + 1`.
4. List every file changed at the end of your reply.
```
