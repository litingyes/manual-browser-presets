# google-flow-music Site Guide

Operational playbook for Google Flow Music (`https://www.flowmusic.app/`) using `manual-browser` with careful pacing, anti-double-billing cooldowns, and public-clip privacy awareness.

## Entrypoints & Routes

- **Canonical workspace**: `https://www.flowmusic.app/` (`flowmusic.app` and `flowmusic.google` redirect here).
- **Signed-in session routes**: `https://www.flowmusic.app/session`, `https://www.flowmusic.app/session/<session-id>`, and `https://www.flowmusic.app/session?side=1` (fresh isolated side chat via `button "New side chat"`).
- **Separate authentication flow**: `sb.flowmusic.app/auth/v1/authorize` -> `accounts.google.com` -> `sb.flowmusic.app/auth/v1/callback` -> `www.flowmusic.app/auth`. Flow Music uses its own Supabase session, so signing in to `flow.google.com` does not automatically sign you in here.
- **Pricing & terms**: `https://www.flowmusic.app/pricing` (gated by `handoff_required`) and `https://www.flowmusic.app/terms` (redirects to Google Terms of Service).
- **Public clip delivery host**: `storage.googleapis.com/producer-app-public/clips/<clip-id>.m4a` and `.wav` (unsigned public URLs by default).

## Core Workflows

### 1. Pre-flight, Privacy & Credits Check

1. Open `https://www.flowmusic.app/` and run `manual-browser snapshot -i`.
2. Dismiss the cookie notice if shown (`No thanks`).
3. Confirm with the user that **generated clips are reachable via unlisted public URLs by default** and default to community remix enabled. Do not generate confidential or private audio without disclosing this first.
4. Check the displayed credit balance and model selector via `button "Producer settings"` -> `dialog "Producer settings"` -> `combobox "Music model, ..."` (observed `Lyria 4`; older accounts or tiers may show `Lyria 3.5` / `Lyria 3 Pro`). Each song generation debits roughly **5 credits (60 tokens)**, where 1 credit equals 12 tokens.

### 2. Direct Compose Form (Preferred for Predictable Prompts)

Prefer the Compose form in `create` mode whenever prompt fidelity matters:
- Sends the prompt directly without the producer chat agent rewriting it or interrupting with clarifying questions.
- Put genre, mood, instrumentation, and optional `<N> bpm` tempo in the sound/style prompt.
- For instrumental cues, use `[Instrumental]` in the lyrics field (optionally paired with `[End - M:SS]` as a rough hint — exact duration is not enforced).

### 3. Producer Chat Workflow (Prompt Input -> Send & Wait)

1. Click `button "New side chat"` before generating an unrelated cue so the producer does not inherit context from an earlier song thread.
2. Locate the `textbox` named `"Chat message"` (visual placeholder `"Message Producer"`) via `snapshot -i`.
3. Use `fill` with a fully specified prompt covering genre, mood, instrumentation, vocals vs instrumental, tempo, and approximate duration.
4. Click `"Send message"` (or `press Enter`). Both actions enforce a 30-second cooldown to prevent duplicate charges.
5. If the producer agent responds with clarifying options (up to 5 choices plus a delegate option such as `"Your call!"` / `"你来定！"`), either ask the user which option they prefer or reply in the same conversation rather than starting a fresh chat.
6. After the clip card appears, clicking `link "<title>"` opens the right-hand **Song** detail drawer (URL stays on `/session/...`) showing the actual rewritten `Style` prompt and `Lyrics` (for example `[Instrumental]`).

### 4. Export & Download (Verified Radix Submenu Flow)

1. Click `button "More options for <title>"` (available on the chat clip card, the Song detail drawer, and the bottom player bar).
2. Click `menuitem "Download"`.
3. Immediately run `manual-browser press ArrowRight` to open and focus the format submenu without moving the pointer (avoids Radix mouse-away `stale_ref`).
4. Select the format via keyboard:
   - `M4A` (item 0, AAC-LC 48 kHz stereo with embedded cover art): `manual-browser press Enter`.
   - `MP3` (item 1): `manual-browser press ArrowDown` once, then `press Enter`.
   - `WAV` (item 2): `manual-browser press ArrowDown` twice, then `press Enter`.
   - `As stems` (item 3, cooldown-guarded): `manual-browser press ArrowDown` three times, then `press Enter`.
5. Run `manual-browser wait 4000` and verify `<title>.<ext>` landed in Chrome's downloads folder.
6. Other clip tools in the same menu include `Open in editor BETA`, `Edit details`, `Trim`, `Split stems`, `Create video`, `Add to playlist`, `Add to queue`, and `Save as ingredient`. When an exact cue duration is required (for example a 30-second film bed), trim or loop the downloaded file locally or via `Trim` instead of spending extra credits regenerating.
7. Check `Publish Link only` / sharing settings and turn off `"Allow community remix"` when remixing and downloads by others should be disabled.

## Interactive Landmarks & Pitfalls

- **Primary landmarks**:
  - Navigation & settings: `button "New side chat"`, `button "Producer settings"` (`combobox "Music model, ..."`, `button "My progress"`, `button "Instructions"`, `button "Flows"`, `button "Memories"`), `tab "Library"` / `tab "Explore"`, and Library category tabs (`Songs`, `Playlists`, `Ingredients`, `Spaces`, `Music videos`).
  - Composer: `textbox "Chat message"` (placeholder `"Message Producer"`), `button "Add audio or image"`, `button "Voice mode"`, `button "Send message"`, and `button "No thanks"` (cookie banner).
  - Post-submit button swap: once the prompt is sent and the input clears, Flow Music replaces `button "Send message"` with `button "Make another with your last prompt"` — a one-click regeneration button guarded by `generate-song-cooldown` so it cannot accidentally spend another 5 credits.
  - Clip cards: `button "Play <title>"`, `link "<title>"`, `button "Remix <title>"`, `button "Like <title>"`, and `button "More options for <title>"`.
  - Song detail drawer (opens on `link "<title>"`): `heading "<title>"`, `Play <title>`, `Like <title>`, `Share <title>`, `More options for <title>`, `Remix`, `Style` (actual rewritten prompt), and `Lyrics`.
  - `More options for <title>` menu items: `Remix`, `Open in editor BETA`, `Edit details`, `Share`, `Publish Link only` (handoff-gated), `Download` (`M4A`, `MP3`, `WAV`, `As stems`), `Add to playlist`, `Add to queue`, `Create video` (cooldown-guarded), `Split stems` (cooldown-guarded), `Trim`, `Save as ingredient`, `Report`, `Dislike`, and `Delete` (handoff-gated).
- **Radix `Download` submenu `stale_ref` pitfall**: Hovering `Download` or moving the pointer / taking a screenshot before clicking a submenu item can dismiss the submenu and yield `stale_ref`. Always use `click "Download"` -> `press ArrowRight` -> optional `press ArrowDown` -> `press Enter`.
- **Agent prompt rewriting & questions**: The chat producer rewrites prompts and can emit clarifying option cards instead of calling song generation immediately. Use Compose `create` mode when available for deterministic control.
- **Duration hints are not hard caps**: Measured 10-second requests delivered `0:20` via Producer Chat, and 30-second requests produced ~59s via chat and ~126s via direct compose with `[End - 0:30]`. Always plan to trim or loop for fixed-length cues.
- **Double-billing risk**: Never re-submit while a song is already generating. Submit clicks, `"Make another with your last prompt"`, and `Enter` in `"Chat message"` share a 30-second cooldown (`generate-song-cooldown` and `chat-enter-submit-cooldown`).
- **Default public visibility**: Clips marked `unlisted` remain accessible to anyone holding the clip URL, and community remix defaults to on.

## Reliable Wait Signals

- **Workspace ready**: `manual-browser snapshot -i` shows the `"Chat message"` textbox or Compose form without `"Sign in with Google"`.
- **Generation progress**: Poll with `manual-browser wait 8000` followed by `manual-browser snapshot -i --delta`. Typical generation takes ~20–45 seconds; allow up to 3–5 minutes under load.
- **Completed clip signals**: The side chat title updates from a timestamp to a generated title, a clip card renders with `button "Play <title>"`, duration/style metadata (e.g., `0:20 • Warm acoustic folk`), and `Remix` / `Like` / `More options` controls, and the composer button flips from `"Send message"` to `"Make another with your last prompt"`.
- **Distinguish clarifying questions from generation**: A card presenting selectable options means no song was queued yet; a generated clip card exposes a title, duration/player controls, and options menu.
- **Reconcile before retrying**: If a wait times out or looks stuck, run `manual-browser reload` and inspect recent clips/conversations before submitting again so you do not spend another 5 credits.

## Handoff & Safety Boundaries

- **OAuth & verification handoff**: Google OAuth, `sb.flowmusic.app/auth/*`, `www.flowmusic.app/auth*`, and sign-in or identity-verification prompts trigger `handoff_required`. Ask the user to complete sign-in in Chrome until back on `https://www.flowmusic.app/`, then run `manual-browser preset resume`.
- **Billing & plan upgrades**: `/pricing`, `/billing`, Google One/Google Pay hosts, and upgrade/checkout controls trigger `handoff_required` for manual confirmation.
- **Rights & provenance**: Usage is governed by the Google Terms of Service and Generative AI Prohibited Use Policy (Google does not claim ownership; the user is responsible for lawful use, third-party rights, and truthful AI provenance). No plan-specific commercial licence difference is published.
- **Public publishing & deletions**: Explicitly publishing a track publicly and deleting songs, clips, conversations, or account data trigger `handoff_required`.
- **Clean boundaries**: Keep preset files and logs free of bearer tokens, Supabase session cookies, API keys, and signed/user-private URLs.
