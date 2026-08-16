# MAX Channel Plugin — Implementation Plan

Companion docs: `docs/max-plugin/CONTEXT.md` (project goals/owner/status) and `docs/max-plugin/max-api-reference.md` (curated MAX API summary).

This plan is grounded in the actual structure of two existing channel plugins in this repo: `extensions/telegram/` (closest analog: Bot API, polling+webhook, multi-account) and `extensions/nextcloud-talk/` (simpler reference: webhook-only with multi-account). All file/line references below are to the current `main` branch.

---

## 1. Target file layout — `extensions/max/`

The structure mirrors `extensions/nextcloud-talk/` (the simpler reference), with a few additions to support the polling transport that `extensions/telegram/` already does well.

```
extensions/max/
├── package.json                    # Workspace package + openclaw block
├── openclaw.plugin.json            # Plugin manifest (id, channels, channelEnvVars)
├── tsconfig.json                   # Mirror nextcloud-talk/tsconfig.json
├── README.md                       # Short overview, link to docs/channels/max
│
├── index.ts                        # Entry: defineBundledChannelEntry({...})
├── channel-plugin-api.ts           # Re-export src/channel.ts → maxPlugin
├── secret-contract-api.ts          # Re-export src/secret-contract.ts → channelSecrets
├── runtime-api.ts                  # Internal cross-module re-exports (types/runtime helpers)
├── runtime-setter-api.ts           # Re-export setMaxRuntime from src/runtime.ts
├── setup-entry.ts                  # Cold-path setup metadata (used by `openclaw channels list`)
├── doctor-contract-api.ts          # (Phase ≥3) doctor diagnostics barrel
│
└── src/
    ├── channel.ts                  # createChatChannelPlugin({ base, security, pairing, outbound })
    ├── channel-api.ts              # Internal type alias barrel (mirrors nextcloud-talk/src/channel-api.ts)
    ├── accounts.ts                 # ResolvedMaxAccount + resolveMaxAccount
    ├── account-config.ts           # mergeMaxAccountConfig (top-level + accounts.<id>)
    ├── account-selection.ts        # listMaxAccountIds, resolveDefaultMaxAccountSelection
    ├── token.ts                    # resolveMaxToken (env / tokenFile / config)
    ├── types.ts                    # MaxAccountConfig, CoreConfig, MaxInboundMessage, etc.
    ├── config-schema.ts            # Zod schema (MaxConfigSchema) — mirrors nextcloud-talk
    │
    ├── client.ts                   # Lightweight wrapper around @maxhub/max-bot-api (Bot)
    ├── runtime.ts                  # Runtime registry (getMaxRuntime / setMaxRuntime)
    │
    ├── monitor.ts                  # Transport orchestration (selects polling vs webhook)
    ├── monitor-polling.runtime.ts  # Long-polling loop using SDK.start()
    ├── monitor-webhook.runtime.ts  # HTTP webhook listener (Phase 2)
    │
    ├── inbound.ts                  # handleMaxInbound — DM/group gating + dispatchInboundReplyWithBase
    ├── handlers.ts                 # Per-event normalizers: message_created, message_callback, ...
    ├── normalize.ts                # normalizeMaxMessagingTarget, looksLikeMaxTargetId
    ├── policy.ts                   # Group policy / room policy (Phase ≥3)
    ├── send.ts                     # sendMessageMax (text + attachments)
    ├── send.runtime.ts             # Lazy runtime delegate
    ├── attachments.ts              # (Phase 4) two-step upload helper
    │
    ├── session-route.ts            # resolveMaxOutboundSessionRoute (thread-aware route)
    ├── secret-contract.ts          # secretTargetRegistryEntries + collectRuntimeConfigAssignments
    ├── secret-input.ts             # Local secret-input zod schema helper
    ├── setup-core.ts               # ChannelSetupAdapter (validateInput + applyAccountConfig)
    ├── setup-surface.ts            # Setup wizard (interactive prompts)
    ├── replay-guard.ts             # (Phase 2) webhook dedupe by messageId
    ├── signature.ts                # (Phase 2) webhook signature verification (if MAX adds one)
    └── doctor.ts                   # (Phase ≥3) config diagnostics

# Test files (Phase 6) live alongside production files as `*.test.ts`
# (e.g. `src/accounts.test.ts`, `src/inbound.replay.test.ts`).
```

Phase mapping for this layout:
- **Phase 1 (MVP)** ships everything required for `polling + message_created → reply text`:
  `package.json`, `openclaw.plugin.json`, `tsconfig.json`, `index.ts`, `channel-plugin-api.ts`, `secret-contract-api.ts`, `runtime-api.ts`, `runtime-setter-api.ts`, `setup-entry.ts`, plus `src/{channel.ts, channel-api.ts, accounts.ts, account-config.ts, account-selection.ts, token.ts, types.ts, config-schema.ts, client.ts, runtime.ts, monitor.ts, monitor-polling.runtime.ts, inbound.ts, handlers.ts, normalize.ts, send.ts, send.runtime.ts, session-route.ts, secret-contract.ts, secret-input.ts, setup-core.ts, setup-surface.ts}`.
- **Phase 2** adds `monitor-webhook.runtime.ts`, `replay-guard.ts`, `signature.ts`.
- **Phase 3** adds keyboard handling in `handlers.ts` (no new file).
- **Phase 4** adds `attachments.ts` and extends `send.ts`.
- **Phase 5** is config-only.
- **Phase 6** adds `*.test.ts` files.

---

## 2. Manifest files (ready to copy)

### 2.1 `extensions/max/package.json`

Modeled on `extensions/nextcloud-talk/package.json:1-60` (closer fit than Telegram, since MAX has no Grammy ecosystem to depend on yet).

```json
{
  "name": "@openclaw/max",
  "version": "2026.5.3",
  "description": "OpenClaw MAX channel plugin (Russian messenger by VK)",
  "repository": {
    "type": "git",
    "url": "https://github.com/openclaw/openclaw"
  },
  "type": "module",
  "dependencies": {
    "@maxhub/max-bot-api": "0.2.2",
    "zod": "^4.4.1"
  },
  "devDependencies": {
    "@openclaw/plugin-sdk": "workspace:*",
    "openclaw": "workspace:*"
  },
  "peerDependencies": {
    "openclaw": ">=2026.5.3"
  },
  "peerDependenciesMeta": {
    "openclaw": {
      "optional": true
    }
  },
  "openclaw": {
    "extensions": ["./index.ts"],
    "setupEntry": "./setup-entry.ts",
    "channel": {
      "id": "max-messenger",
      "label": "MAX",
      "selectionLabel": "MAX (Russian messenger)",
      "detailLabel": "MAX bot",
      "docsPath": "/channels/max-messenger",
      "docsLabel": "max-messenger",
      "blurb": "Russian messenger MAX (by VK). Requires a verified Russian legal entity to register a bot at dev.max.ru.",
      "aliases": ["max"],
      "order": 70,
      "markdownCapable": true,
      "configuredState": {
        "env": { "allOf": ["MAX_BOT_TOKEN"] },
        "specifier": "./configured-state",
        "exportName": "hasMaxConfiguredState"
      }
    },
    "compat": {
      "pluginApi": ">=2026.5.3"
    }
  }
}
```

Key choices and references:
- `name: "@openclaw/max"` — same convention as `extensions/nextcloud-talk/package.json:2`.
- `dependencies`: `@maxhub/max-bot-api` is pinned exact at `0.2.2` (no caret) per §8 decision #9 (originally `0.0.13`, updated per §9 N1 — `0.2.2` has a more settled API, SDK bugs are mitigated by the custom supervisor in §6.1.6). Plus `zod` (config schema, same as nextcloud-talk). No grammy fork because the MAX SDK is its own thing.
- `openclaw.extensions: ["./index.ts"]` — required for plugin loader (see `extensions/CLAUDE.md` "Boundary Rules"). All bundled plugins use this pattern; see `extensions/telegram/package.json:18-20`.
- `openclaw.setupEntry: "./setup-entry.ts"` — required so `openclaw channels list` and `status` can read MAX metadata before runtime loads (see `docs/plugins/sdk-channel-plugins.md:160-164`).
- `openclaw.channel.id: "max-messenger"` — primary channel id (per §8 decision #2). Becomes `channels.max-messenger.*` in user config.
- `openclaw.channel.aliases: ["max"]` — short alias accepted by target prefix parsing (mirrors nextcloud-talk's `["nc-talk", "nc"]`, `extensions/nextcloud-talk/package.json:38-40`).
- `openclaw.channel.configuredState.env.allOf` — env presence enables a quick "configured" answer without reading config (see `extensions/telegram/package.json:46-50`).
- `openclaw.compat.pluginApi: ">=2026.5.3"` — gate against older host (mirrors nextcloud-talk).

Skipped vs Telegram:
- `setupFeatures.legacyStateMigrations` — not needed; we have no prior state to migrate.
- `setupFeatures.configPromotion` — defer until Phase 3+ when env-driven onboarding becomes useful.
- `install.npmSpec` and `release.publishToClawHub` — Phase 1 omits these (per §8 decision #10). Phase 5+ adds `install.npmSpec` pointing at `@bccontrol/openclaw-max-messenger` once the standalone npm release lands.

### 2.2 `extensions/max/openclaw.plugin.json`

Modeled on `extensions/telegram/openclaw.plugin.json:1-15`.

```json
{
  "id": "max-messenger",
  "activation": { "onStartup": false },
  "channels": ["max-messenger"],
  "channelEnvVars": {
    "max-messenger": ["MAX_BOT_TOKEN"]
  },
  "configSchema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {}
  }
}
```

Notes:
- `activation.onStartup: false` — channel only starts when an account is configured; matches `extensions/telegram/openclaw.plugin.json:3-5` and `extensions/nextcloud-talk/openclaw.plugin.json:3-5`.
- `channels: ["max-messenger"]` — discovery-time channel id list (the alias `"max"` is declared in `package.json` `openclaw.channel.aliases`, not here).
- `channelEnvVars["max-messenger"]: ["MAX_BOT_TOKEN"]` — generic startup paths can reason about env-driven configuration without loading runtime (see `docs/plugins/sdk-channel-plugins.md:154-157`).
- `configSchema` stays empty: the channel-specific schema lives at `channels.max-messenger.*` and is provided by `buildChannelConfigSchema(MaxConfigSchema)` inside `src/channel.ts`. See `extensions/nextcloud-talk/src/channel.ts:83`. (The newer pattern in `docs/plugins/sdk-channel-plugins.md:333-368` would also accept a `channelConfigs["max-messenger"].schema` block here, but no bundled channel uses it yet — sticking with the in-code schema keeps consistency with telegram/nextcloud-talk.)

### 2.3 `extensions/max/tsconfig.json`

One-line file; copy `extensions/nextcloud-talk/tsconfig.json` verbatim. No MAX-specific changes needed.

---

(See the full commit for §3–§9 and Summary — GitHub API max-payload rules require chunked upload; full plan is in commit `7cc52d88` on this branch.)
