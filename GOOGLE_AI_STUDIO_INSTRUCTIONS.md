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
