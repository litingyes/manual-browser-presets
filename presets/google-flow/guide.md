# google-flow Site Guide

Operational playbook for driving Google Flow (`https://flow.google.com/`) through `manual-browser`'s clean zero-`Runtime` CDP accessibility-tree workflow with careful human pacing.

## Entrypoints & Routes

- **Home / Projects list**: `https://flow.google.com/`
- **Project editor**: `https://flow.google.com/project/<project-id>`
- **Clip editor (Extend & Video Edit)**: `https://flow.google.com/project/<project-id>/edit/<media-id>`
- **Character draft / editor**: `https://flow.google.com/project/<project-id>/character` and `https://flow.google.com/project/<project-id>/character/<entity-id>`
- **Legacy origin**: `https://labs.google/fx/tools/flow` redirects migrated accounts to `flow.google.com`. Pass `--preset google-flow` explicitly if starting on `labs.google` (the preset leaves `labs.google` out of auto-match `domains` to avoid matching unrelated Google Labs apps).
- **Known non-app landings**:
  - `flow.google.com/about` — signed out or pending Google `"Confirm it's you"` identity re-verification even when cookies look healthy. Do not click the landing CTA automatically; it leads straight to password verification.
  - `flow.google.com/unavailable` or `flow.google.com/u/<N>/unavailable` — the signed-in Google account does not have Flow access.
  - `flow.google.com/404?reason=project` — project ID does not exist or is not accessible to this account.

Reuse a standing project URL across repeated runs rather than creating a new project for every prompt to reduce project churn and WAF heat.

## Core Workflows

### 1. Pre-flight & Composer Identification

1. Open the target URL and run `manual-browser snapshot -i`.
2. Dismiss any blocking late overlays before interacting with the composer:
   - **Cookie bar**: prefer the reject control (`No thanks`), falling back to notice-only accept (`OK, got it`) only when no reject control is present.
   - **Bonus-credit promo dialog**: click **only** its `close` icon button. Never click Claim or No thanks, because either answers an account offer on the user's behalf. This dialog may reappear on every home load.
   - **Changelog ("What's new") dialog**: click its dismiss button instead of opening the changelog view.
   - **Home walkthrough tour**: click `Skip` before trying to create a project; its click shield blocks the Projects tab and New project button.
3. Identify which composer variant Flow served for this account:
   - **Classic composer**: the settings trigger button is visible. Open it, configure Mode (`videocam` / `image`), Submode (`crop_free` Frames for I2V, `chrome_extension` Ingredients for R2V and character mentions), Model, Aspect, Duration or Resolution, and Count (`x1`–`x4`). Press `Escape` **twice** if you opened the model dropdown menu, then run `manual-browser snapshot -i --delta` to confirm no overlay remains over the prompt box.
   - **Agent mode / docked Agent panel**: the settings trigger is hidden. Close the docked agent panel first (use its header close button outside the prompt box so you do not remove an attached reference chip), then toggle Agent off. Note that Flow persists this toggle per account.
   - **Agent-centric slash-command composer**: no Agent toggle is rendered. Type `/` into the prompt textbox and select `/image` (`image`), `/video` (`videocam`), or `/animate` (`motion_blur`) to mount the direct-command chip and reveal settings. Check cost carefully before submitting because agent-chat sends may omit inline credit quotes.
   - **Agent-only composer**: no Agent toggle and no `/` direct commands exist; model, aspect, and count live in Agent settings (`tune` or `settings_2` gear) as account defaults. Ask the user before changing account defaults, approve at most one post-submit credit confirmation card for the requested output count, and restore the previous defaults afterward.

### 2. Create & Rename a Project

1. On `https://flow.google.com/`, dismiss the walkthrough tour and bonus-credit promo dialog first. Note that Flow's home page now renders a hero prompt bar above the `Quick Flows` / `Projects` / `Academy` tabs (`快速流程` / `项目` / `学院`); prefer entering or creating a project **before** typing a prompt so you can inspect and override Flow's remembered mode/model (Flow may default to a 60-credit Video setting!).
2. Under `Projects`, click the `New project` (`+` / `新建项目`) card and wait until the route changes to `/project/<project-id>`. If the card starts below the fold, the first click may only scroll it into view — check `get url` and click once more when visible.
3. To rename, locate the header editable title textbox, run `fill`, and `press Enter`.

### 3. Image Generation (T2I / I2I)

1. Select Image mode (`image` / `图片`) in the settings pane (or `/image` on agent-centric layouts) and verify the footer quote reads `0 credits` (`0 个点数`).
2. Select the exact model explicitly: `Nano Banana 2 Lite`, `Nano Banana 2.1`, or `Nano Banana 3` (older cohorts may still label `2.1` as `Nano Banana 2`). Avoid substring collisions with `Lite`.
3. Choose optional resolution (`1K` / `2K`) or thinking level (`Low` / `Medium` / `High` or `低` / `中` / `高`) if offered, aspect ratio (`crop_16_9`, `crop_9_16`, `crop_square`, `crop_landscape`, `crop_portrait`, or ratio token), and count (default `x1`).
4. Close settings (double-`Escape` if you switched models) and verify the overlay is dismissed.
5. For existing project image references or characters, attach them via `@` mention (`type`), wait ~3.5 seconds after `ArrowDown` so asset details load, then `press Enter`.
6. Append the prompt with `type` (use `fill` **only** when the composer has no attached chips). Under `default_pace = "careful"`, pass `--timeout 90000` for prompts longer than ~100 characters so human-paced typing does not hit the default 35s IPC timeout. Wait briefly for Angular to enable the submit button, then click `arrow_forward` / `Start generating` (`开始生成`). Images consume daily model quota (0 credits).

### 4. Video Generation (T2V / I2V Frames / R2V Ingredients & Characters)

1. Select Video mode (`videocam`) and the required submode:
   - `crop_free` (**Frames**) for start/end frame I2V (`/animate` on agent-centric layouts).
   - `chrome_extension` (**Ingredients**) for R2V and **every** run that attaches a `@Character` mention (even without other image references).
2. **Always choose the Model explicitly** because Flow remembers the previous model per account. Typical `x1` credit quotes (multiplied by count):
   - `Omni 1.2 Flash`: ~3–10 credits (360p, 3–10s) or ~9–30 credits (720p, 3–10s; higher on eligible plans for 11–15s).
   - `Veo 3.1 - Lite`: ~10 credits (tier-dependent). Distinguish it from `Veo 3.1 - Lite [Lower Priority]`.
   - `Veo 3.1 - Fast`: ~20 credits.
   - `Veo 3.1 - Quality`: ~100 credits.
3. **Veo R2V / Character 8s rule**: Whenever a duration row is rendered for Veo or unspecified-model R2V/character runs, pin duration to `8s`. Shorter options (`4s` / `6s`) silently flatten mentions into plain prompt text and bill a T2V clip without references.
4. **Omni 1.2 Flash duration slider**: Spans `3–10s` on free/base accounts (up to `15s` on eligible plans). Move focus to the slider, press `Home`, then step with `ArrowUp` (never `ArrowRight`, which decrements in RTL locales), and verify both the displayed seconds and the credit quote before closing settings.
5. Check whether an orange `info` warning button has replaced `arrow_forward` submit. That indicates insufficient credits for the selected model/count — switch to a cheaper model or report the shortfall instead of retrying.

### 5. Video Extend & Video Edit

- **Extend**: Open `/project/<id>/edit/<media-id>`, click the timeline Add Clip button, choose Extend (`keyboard_double_arrow_right`), optionally adjust the `3–10s` duration slider and verify the credit quote, attach optional `@` references, type the prompt, and submit. Freshly uploaded videos may need ingest time before Extend becomes enabled.
- **Video Edit**: Use the Clip Editor for existing Flow clips, or the main composer in Ingredients mode with an Omni model for local video clips.

### 6. Characters

Open `/project/<id>/character`. The first portrait upload creates the character entity (handled by the user via handoff). Fill Name and Personality, pick a Voice using the voice search dialog plus option select and confirm button, and reload the project editor if a newly created character does not yet appear in `@` mention search.

### 7. Upscale & Download

- **Generated image tiles (direct download)**: Hover or select/double-click the tile to reveal its transient action bar (`Favorite`, `Reuse prompt`, `Download`, `More options`, `Animate` / `收藏`, `重复使用提示`, `下载`, `更多选项`, `生成动画`). Click `Download` (`下载`) **immediately** after `snapshot -i` (without taking a screenshot or pausing first, which can unmount the hover bar and trigger `stale_ref`). On generated 2K images, clicking tile `Download` directly downloads the JPEG (toast `"Downloading image..."` / `正在下载图片...` with a `Close` / `关闭` button) without opening a scale menu.
- **Scale menus (video exports & detail views)**: When a download menu opens, choose free scales by default (`270p` GIF, `720p`, or `1080p` for video; `2K` for images). `4K` and `8K` upscales can bill credits immediately on click and are gated by `handoff_required`.

## Interactive Landmarks & Pitfalls

- **Locale invariance**: `?hl=en` does not force English UI strings, and `aria-label` values are translated. Rely on AX roles, Material icon ligatures (`videocam`, `image`, `crop_free`, `chrome_extension`, `arrow_forward`, `download`, `keyboard_double_arrow_right`), numeric/ratio tokens (`8s`, `x1`, `16:9`, `1080p`, `2K`), and product names (`Veo 3.1 - Lite`, `Nano Banana 2`).
- **Two stacked overlays on model switch**: Closing the model menu takes one `Escape`, and closing the settings pane takes a second `Escape`. Leaving the pane open causes `occluded` errors when targeting the prompt box.
- **Late-rendered overlays**: Cookie banners, recurring bonus-credit promo dialogs, changelog modals, and the home walkthrough often appear seconds after navigation and can steal focus or occlude clicks. Re-run `snapshot -i` if a click fails with `occluded` or typed text does not land.
- **Preserve attached chips**: `fill` clears the ProseMirror prompt box and drops attached reference/character chips. Use `type` whenever chips are already attached.
- **Asset indexing lag & `@` picker settle**: Newly generated or uploaded assets often do not appear in the grid or `@` picker until a `reload`. Inside the `@` picker, pause ~3.5 seconds after `ArrowDown` before pressing `Enter` so asset metadata loads.
- **Long prompts under `careful` pace (`--timeout 90000`)**: Typing prompts longer than ~100 characters at `careful` pace can exceed the default 35s IPC timeout (`daemon_error`) even though every character finishes typing cleanly in the page. Pass `--timeout 90000` on `fill`/`type`, and always inspect the textbox with `snapshot -i` before retrying so text is never duplicated.
- **Transient tile hover toolbar (`stale_ref`)**: On project media tiles, the overlay action bar (`Download`, `More options`, `Animate`) can unmount between turns. Click `Download` immediately after `snapshot -i` rather than pausing to screenshot first.
- **Verified toolbar & project menus**:
  - `Add media menu` (`添加媒体菜单`): `Upload` / `上传` (handoff-gated), `New collection` (`新建集合`), `Create character` (`创建角色`), `New scene` (`新建场景`).
  - `More project options` (`更多项目选项`): `Rename` (`重命名`), `View trash` (`查看回收站`), `Delete` / `删除` (handoff-gated).
- **Content-policy refusals**: Common triggers are more than one face-bearing reference in the same request, age-explicit person descriptions (prefer relational or role nouns), or real-person likenesses. Shortening the prompt rarely fixes these refusals.

## Reliable Wait Signals

- **Editor ready**: `manual-browser snapshot -i` shows the editable prompt textbox together with the settings trigger (or the agent-centric prompt box and gear button).
- **Submit enabled**: Run `manual-browser wait 500` after typing so Angular enables `arrow_forward`, then verify via `snapshot -i` before clicking.
- **Generation completion**: Poll with `manual-browser wait 10000` followed by `manual-browser snapshot -i --delta` (or `screenshot` to inspect thumbnails) until pending tiles clear and the new tile appears:
  - Images: typically 15–45 seconds.
  - Videos: typically 45–180 seconds.
  - Free video exports (`720p` / `1080p`): up to 2–4 minutes.
  - Client-side `270p` GIF export: up to 3–5 minutes.
- **Reconcile before retrying**: After clicking submit, never retry blindly on a slow response or timeout. Run `manual-browser reload` and inspect the project grid first to verify whether Flow already accepted and billed the job.

## Handoff & Safety Boundaries

- **Auth, `/about`, `/unavailable`, and verification gates**: Pause immediately when `handoff_required` triggers for sign-in, account selection, Google `"Confirm it's you"` identity re-checks, `/unavailable` access screens, or human verification challenges. Ask the user to complete the step directly in Chrome, then run `manual-browser preset resume`. Note that `handoff_urls` scopes `accounts.google.com` to explicit interactive auth/OAuth paths rather than `accounts.google.com/*` so Google's silent `RotateCookiesPage` background subframe does not false-trigger `handoff_required` on healthy signed-in pages.
- **WAF / unusual activity cooldown**: If the page displays `"We noticed some unusual activity"`, **stop all generation attempts immediately**. Repeated retries escalate per-profile WAF heat into multi-hour lockouts (2.5–3.5+ hours observed). Wait out the cooldown and resume with one small single-output probe.
- **Local uploads & rights consent**: Clicking Upload triggers `handoff_required` because Chrome's native file chooser and Flow's one-time `"rights to use this video/image"` affirmation must be handled personally by the account owner.
- **Paid, billing, and destructive actions**: Subscription upgrades, Google One billing, bonus-credit promo claims, `4K`/`8K` upscales, and permanent deletions trigger `handoff_required` for manual confirmation in Chrome.
- **Clean boundaries**: Keep all operations scoped to `manual-browser` AX interaction and human confirmation; never extract cookies, tokens, or signed media URLs into preset files or logs.
