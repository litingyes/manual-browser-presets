# manual-browser-presets

Community-ready declarative site presets for [`manual-browser`](https://github.com/litingyes/manual-browser) (`>= 0.2.0`).

Each preset pairs runtime guardrails (`preset.toml`), a concise 5-section agent playbook (`guide.md`), and shareable verification metadata (`meta.toml`).

## Available Presets

| Preset | Domains | Version | Default Pace | Last Verified | Scope |
| --- | --- | --- | --- | --- | --- |
| [`google-flow`](presets/google-flow/) | `flow.google.com` | `0.1.0` | `careful` | `2026-12-30` | Image & video generation, editing, extend, characters, and export |
| [`google-flow-music`](presets/google-flow-music/) | `www.flowmusic.app`, `flowmusic.app`, `flowmusic.google` | `0.1.0` | `careful` | `2026-12-30` | Lyria song generation, prompt-to-export, and download |

## Install (`github:` Direct Install)

Review the security audit summary with `--dry-run` before approving installation with `--yes`:

```bash
manual-browser preset install github:litingyes/manual-browser-presets/presets/google-flow --dry-run
manual-browser preset install github:litingyes/manual-browser-presets/presets/google-flow --yes

manual-browser preset install github:litingyes/manual-browser-presets/presets/google-flow-music --dry-run
manual-browser preset install github:litingyes/manual-browser-presets/presets/google-flow-music --yes
```

After installation, inspect a preset's playbook or verify its rules on a live tab:

```bash
manual-browser preset guide google-flow
manual-browser preset verify google-flow --live
```

## Package Layout & Strict Verification

Every preset lives under `presets/<name>/` and contains only the three whitelisted UTF-8 files (no `.source.json`, symlinks, or subdirectories):

```text
presets/<name>/
├── preset.toml   # Schema v1 domains, access rules, write budgets, and [[action_rules]]
├── guide.md      # Standard 5-section agent playbook
└── meta.toml     # Metadata v1: version, maintainers, license, tags, min_cli_version, last_verified_at
```

Run strict local validation against the repository root:

```bash
MANUAL_BROWSER_HOME=. manual-browser preset verify --strict --json
```

## Safety & Compliance Boundaries

- Presets are built for polite, authorized workflows on your own accounts.
- Sign-in, 2FA, identity re-checks, CAPTCHA challenges, upload-rights affirmations, billing or plan upgrades, `4K`/`8K` upscales, public publishing, and destructive deletions pause cleanly via `handoff_required` for manual confirmation in Chrome, followed by `manual-browser preset resume`.
- Never store credentials, cookies, tokens, local user paths, or personal data in `preset.toml`, `guide.md`, or `meta.toml`.

## License

[MIT](LICENSE)
