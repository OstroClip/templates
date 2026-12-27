# Multi-Track OTIO Social Templates

16:9 YouTube Intro, 9:16 Creator Hook Reel, and Podcast Split-Screen OpenTimelineIO starter timelines.

| Field | Value |
| :--- | :--- |
| **ID / Slug** | `com.ostro.builtin.templates` |
| **Type** | `templates` (`template`) |
| **Version** | `2.0.0` |
| **Category** | `templates` |
| **Publisher** | Ostro Official |
| **Tier** | Tier 1 · OTIO Templates |
| **Platforms** | macos, windows, linux |
| **Signature** | `Ed25519+SHA-256` |

## Permissions

- `ui:slot`
- `timeline:write`

## Package Contents

- `manifest.json`
- `README.md`
- `ostroext.json`

## Install in OstroClip

Deep link:

```text
ostroclip://install?type=templates&slug=com.ostro.builtin.templates
```

Or fetch directly from the local Studio Store registry:

```bash
curl -s http://127.0.0.1:4110/api/registry/templates/com.ostro.builtin.templates | jq .
```

## Republish

```bash
node scripts/publish-all-extensions.mjs templates/com.ostro.builtin.templates
```
