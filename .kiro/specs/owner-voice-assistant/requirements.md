# Requirements Document

## Introduction

The Owner-Only Voice Assistant feature upgrades the existing SAGE voice assistant in PCAdvisor so that it is exclusively accessible to the site owner/admin. Regular visitors and customers must never see or interact with the voice assistant. Access is granted via a secret passphrase entered through a hidden activation mechanism. Once authenticated, the owner can use a beautifully styled, animated, sci-fi voice interface — matching the app's existing dark navy, neon cyan and purple aesthetic — to query the AI backend using both voice and text, receive spoken responses, and manage the assistant session. Authentication persists for the browser session so the owner does not need to re-enter the passphrase on every page load.

## Glossary

- **Owner**: The site administrator / developer who has knowledge of the secret passphrase and is the sole authorised user of the voice assistant.
- **Visitor**: Any non-authenticated user accessing the PCAdvisor web app; must have no knowledge of or access to the voice assistant.
- **SAGE**: The name of the owner-only voice assistant UI (Smart Advisor for Gadget Evaluation), rendered as a full-screen sci-fi overlay.
- **Secret_Passphrase**: A confidential string known only to the Owner, used to unlock SAGE. Stored securely server-side and never exposed to the frontend.
- **Access_Token**: A short-lived session credential issued by the Flask backend upon successful passphrase verification, stored in `sessionStorage` and sent with every SAGE API request.
- **Activation_Trigger**: The hidden UI mechanism (e.g., a keyboard shortcut or hidden DOM element) that opens the passphrase entry prompt, invisible to Visitors.
- **SAGE_Overlay**: The full-screen animated voice assistant panel rendered only after the Owner is authenticated.
- **Voice_Input**: Browser-based speech-to-text via the Web Speech API (SpeechRecognition).
- **Voice_Output**: Browser-based text-to-speech via the Web Speech API (SpeechSynthesis).
- **Auth_Endpoint**: The Flask route `/owner/auth` that validates the passphrase and issues an Access_Token.
- **SAGE_Chat_Endpoint**: The Flask route `/owner/sage-chat` that accepts queries and returns AI responses, protected by Access_Token validation.
- **Neon_Theme**: The visual design language of the app — dark navy background (`#050510`/`#0d1117`), neon cyan (`#00d4ff`) and purple (`#7c3aed`) glows, animated rings, and monospace terminal font.

---

## Requirements

### Requirement 1: Owner Authentication via Secret Passphrase

**User Story:** As the Owner, I want to authenticate with a secret passphrase so that only I can access the SAGE voice assistant and regular visitors remain unaware of its existence.

#### Acceptance Criteria

1. THE Auth_Endpoint SHALL accept a POST request with a `passphrase` field and compare it against the server-side secret using a constant-time comparison to prevent timing attacks.
2. WHEN the submitted passphrase matches the server-side secret, THE Auth_Endpoint SHALL respond with a signed `access_token` (e.g., a UUID or HMAC token) and a `200 OK` status.
3. WHEN the submitted passphrase does not match, THE Auth_Endpoint SHALL respond with a `401 Unauthorized` status and a generic error message that does not reveal whether the passphrase exists.
4. WHEN authentication succeeds, THE Frontend SHALL store the Access_Token in `sessionStorage` under the key `sage_token` so it does not persist across browser sessions.
5. THE Auth_Endpoint SHALL rate-limit passphrase attempts to a maximum of 5 attempts per IP address per minute, returning `429 Too Many Requests` when exceeded.
6. THE Secret_Passphrase SHALL be loaded from the server-side environment variable `OWNER_PASSPHRASE` and SHALL NOT be hardcoded in source code or exposed in any API response.

---

### Requirement 2: Hidden Activation Trigger

**User Story:** As the Owner, I want a hidden way to open the passphrase entry prompt so that Visitors have no visual indication that a voice assistant exists.

#### Acceptance Criteria

1. THE Activation_Trigger SHALL be a keyboard shortcut (`Ctrl+Shift+O` on Windows/Linux, `Cmd+Shift+O` on macOS) that opens the passphrase entry dialog.
2. THE Activation_Trigger SHALL produce no visible button, link, or label in the page UI that is discoverable by Visitors.
3. WHEN the keyboard shortcut is pressed and the Owner is already authenticated (valid `sage_token` present in `sessionStorage`), THE Frontend SHALL open the SAGE_Overlay directly without re-prompting for the passphrase.
4. WHEN the keyboard shortcut is pressed and no valid `sage_token` is present, THE Frontend SHALL display a compact, styled passphrase entry dialog matching the Neon_Theme.
5. THE passphrase entry dialog SHALL NOT contain any label or heading that reveals its purpose to an uninformed user (e.g., it may display a neutral prompt like "System Access" rather than "Owner Login").
6. IF the user presses `Escape` while the passphrase dialog is open, THEN THE Frontend SHALL close the dialog without any action or error.

---

### Requirement 3: Access-Controlled SAGE Chat Endpoint

**User Story:** As the Owner, I want the SAGE chat API to be protected so that unauthenticated users cannot query the AI backend through the voice assistant route.

#### Acceptance Criteria

1. THE SAGE_Chat_Endpoint SHALL require a valid `X-SAGE-Token` header on every request; requests without this header SHALL receive `401 Unauthorized`.
2. WHEN a request arrives at THE SAGE_Chat_Endpoint with an invalid or expired Access_Token, THE SAGE_Chat_Endpoint SHALL respond with `403 Forbidden` and SHALL NOT process the query.
3. WHEN a valid Access_Token is present, THE SAGE_Chat_Endpoint SHALL forward the query to the existing Groq LLM pipeline (same model and SYSTEM_PROMPT as the `/chat` endpoint) and return the AI response.
4. THE SAGE_Chat_Endpoint SHALL accept the same request fields as the existing `/chat` endpoint (`message`, `budget`, `use_case`) so the existing AI logic is fully reused without duplication.
5. THE SAGE_Chat_Endpoint SHALL be registered at the path `/owner/sage-chat` and SHALL NOT conflict with or replace the existing `/chat` endpoint used by regular Visitors.

---

### Requirement 4: SAGE Voice Assistant UI — Neon Sci-Fi Overlay

**User Story:** As the Owner, I want the SAGE voice assistant to display a beautiful full-screen animated interface that matches the app's dark neon aesthetic, so that the experience feels premium and on-brand.

#### Acceptance Criteria

1. THE SAGE_Overlay SHALL cover the full viewport (`position: fixed; inset: 0`) with a deep dark background (`#050510`) and SHALL hide the page scroll when active.
2. THE SAGE_Overlay SHALL display an animated central avatar element labelled "S.A.G.E" in neon cyan with at least two concentric pulsing ring animations using the existing `--cyan` and `--purple` CSS variables.
3. WHILE SAGE is in idle state, THE SAGE_Overlay SHALL display at least one continuously animated element (e.g., ring pulse or ambient glow) so the UI never appears static.
4. WHEN Voice_Input is active (Owner is speaking), THE SAGE_Overlay SHALL visually indicate the listening state by animating the avatar ring in alternating cyan-to-purple colour using a CSS keyframe animation.
5. THE SAGE_Overlay SHALL include a scrollable terminal-style log panel in monospace font that displays timestamped entries for Owner queries and SAGE responses.
6. THE SAGE_Overlay SHALL display a persistent status bar (e.g., "● SYSTEMS ONLINE", "● LISTENING", "● SPEAKING") in neon cyan using monospace lettering.
7. THE SAGE_Overlay SHALL include a bottom toolbar containing icon buttons for: microphone toggle, text input toggle, terminal clear, stop speech, and close — all styled consistently with the Neon_Theme using semi-transparent backgrounds and cyan/purple border highlights.
8. THE SAGE_Overlay SHALL include an inline text input field (hidden by default, revealed on demand) that allows the Owner to submit queries by typing when Voice_Input is unavailable.

---

### Requirement 5: Voice Input (Speech-to-Text)

**User Story:** As the Owner, I want to speak my queries to SAGE so that I can interact hands-free with the AI assistant.

#### Acceptance Criteria

1. WHEN the Owner activates the microphone button, THE Voice_Input SHALL request browser microphone permission via `navigator.mediaDevices.getUserMedia` before starting speech recognition.
2. IF microphone permission is denied by the browser, THEN THE SAGE_Overlay SHALL display an error message in the terminal log and reveal the text input field as a fallback, without crashing.
3. WHEN speech recognition is active and the browser provides interim results, THE SAGE_Overlay SHALL display the partial transcript in the status bar (truncated to 50 characters) so the Owner can see SAGE is hearing them.
4. WHEN speech recognition produces a final result, THE Frontend SHALL send the transcribed text to THE SAGE_Chat_Endpoint and display the query in the terminal log attributed to "You".
5. THE Voice_Input SHALL use `continuous: false` and `interimResults: true` so each spoken sentence is treated as one complete query.
6. IF the speech recognition engine returns a `no-speech` error, THEN THE SAGE_Overlay SHALL display "No speech detected. Please try again." in the terminal log and reset to idle state.
7. WHERE the browser does not support the Web Speech API (SpeechRecognition), THE SAGE_Overlay SHALL display an informational message in the terminal log and automatically reveal the text input field.

---

### Requirement 6: Voice Output (Text-to-Speech)

**User Story:** As the Owner, I want SAGE to speak its responses aloud so that I can receive information without reading the screen.

#### Acceptance Criteria

1. WHEN THE SAGE_Chat_Endpoint returns a response, THE Voice_Output SHALL synthesise the first 300 characters of the AI text using `window.speechSynthesis`.
2. THE Voice_Output SHALL prefer a female English voice by checking against a prioritised list of known voice names (e.g., "Microsoft Zira", "Samantha", "Google UK English Female") before falling back to the browser default.
3. WHILE THE Voice_Output is speaking, THE SAGE_Overlay SHALL animate the avatar ring and update the status bar to "● SPEAKING...".
4. WHEN THE Voice_Output finishes speaking, THE SAGE_Overlay SHALL reset the avatar ring animation and update the status bar to "● READY".
5. THE SAGE_Overlay toolbar SHALL include a stop-speech button that calls `window.speechSynthesis.cancel()` and resets the status bar to "● READY".
6. IF `window.speechSynthesis` is not available in the browser, THEN THE SAGE_Overlay SHALL silently skip TTS without displaying an error, and display the full response in the terminal log only.

---

### Requirement 7: Session Persistence and Logout

**User Story:** As the Owner, I want my authentication to persist for the browser session so I don't have to re-enter the passphrase every time I open SAGE, and I want a way to log out.

#### Acceptance Criteria

1. WHEN the Owner successfully authenticates, THE Frontend SHALL store the Access_Token in `sessionStorage` so it is automatically cleared when the browser tab is closed.
2. WHEN the keyboard shortcut is triggered and a valid `sage_token` exists in `sessionStorage`, THE Frontend SHALL open SAGE_Overlay directly without re-prompting for the passphrase.
3. THE SAGE_Overlay SHALL include a close button that hides the overlay and stops any active Voice_Input or Voice_Output without destroying the session token.
4. THE SAGE_Overlay SHALL include a logout/session-end action (e.g., a power button with a long-press or double-click gesture, or a dedicated button) that clears `sage_token` from `sessionStorage` and closes the overlay, requiring re-authentication on next activation.
5. WHEN THE Frontend sends a request to THE SAGE_Chat_Endpoint and receives a `403 Forbidden` response, THE Frontend SHALL clear `sage_token` from `sessionStorage` and display a "Session expired — re-authenticate" message in the terminal log.

---

### Requirement 8: Visitor Invisibility

**User Story:** As the Owner, I want to ensure that regular Visitors of the PCAdvisor site have absolutely no knowledge of or interaction with the SAGE voice assistant.

#### Acceptance Criteria

1. THE SAGE_Overlay HTML element SHALL be present in the DOM but SHALL have `display: none` by default and SHALL NOT be reachable via any visible link, button, or navigation element.
2. THE Frontend JavaScript for SAGE SHALL NOT expose any globally-named function (e.g., `window.openSAGE`) that a browser console user could accidentally call.
3. THE Auth_Endpoint and SAGE_Chat_Endpoint SHALL NOT appear in any publicly documented API list, sitemap, or `robots.txt` disallow entry that would reveal their existence.
4. WHEN a Visitor (unauthenticated request) directly accesses THE Auth_Endpoint or SAGE_Chat_Endpoint URL, THE Flask backend SHALL return a `404 Not Found` response rather than `401`, so the route itself is not confirmed to exist.
5. THE SAGE_Overlay SHALL NOT render any text, label, or metadata that references "admin", "owner", or "voice assistant" in a way that would be indexed by search engines or screen readers when the overlay is hidden.
