# hermes-lang-ko

> **Beemo95 fork — Hermes v1.0.0 base catalog translation finalized (unreleased, runtime not validated).** 5,995 of 6,102 base keys (98.2%) are covered: 3,763 migrated entries and 2,232 newly translated entries. The 107 remaining keys comprise 71 unchanged values, 7 array/object-returning entries and 29 entries requiring conditional logic. See [intentional fallbacks](TRANSLATION_FALLBACKS.md). Classic and redesign share the same language-pack layer; different wording cannot be supplied independently. Static checks and simulated interpolation were performed, but the official validator, actual app runtime and installation have not been tested. Use Option C to try this branch. Targets Hermes v1.0.0 or later.

**Korean language pack for Hermes Desktop.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

한국어 문서: [README.ko.md](./README.ko.md)

Hermes already ships Korean for the CLI and messaging gateway (`locales/ko.yaml`) and for the TUI (`ko.tui.yaml`). The Desktop app is the one surface without Korean. This pack fills only that gap with `locales/ko.desktop.yaml`, and leaves the bundled Korean catalogs in charge of everything else.

It is a text-only language pack: two YAML files, a `plugin.yaml`, and an `__init__.py` whose `register()` does nothing (see below). The Hermes backend serves the strings to Desktop over `i18n.catalog`, where they are merged over the bundled English catalog. Any string the pack does not cover stays in English.

## Requirements

- Hermes Agent 1.0.0 or later for both the backend and Desktop app, as specified by this branch's `plugin.yaml`. The catalog is aligned with v1.0.0 base keys.

## Install

This fork's working branch is not released. **Use Option C to try `hermes-v1.0.0`.** Options A/B retain the original upstream installation examples; they do not install this branch.

### Option A — Hermes Desktop

Capabilities → Plugins → **Install from Git**, enter `https://github.com/dandacompany/hermes-lang-ko`, then **Review repository** and **Install**. Then set the language (Option B's last line, or the Desktop language switcher) and restart Desktop.

### Option B — `hermes plugins install`

```bash
hermes plugins install hermes-lang-ko          # from the plugin catalog
hermes plugins install dandacompany/hermes-lang-ko   # directly from this repository
hermes config set display.language ko
```

Restart Desktop (and any running gateway or TUI) so it reloads the language list. Korean then appears as **한국어** in the Desktop language switcher.

Plugins are per profile. Install the pack in the profile your Desktop backend runs, or pass `-p <profile>`.

### Option C — personal overlay, no plugin

Download `locales/ko.desktop.yaml` from this branch, back up any existing file, copy it to the target profile's `<HERMES_HOME>/locales/ko.desktop.yaml`, set `display.language` to `ko`, and restart Desktop and the gateway. A plugin pack takes precedence over the overlay when both exist.

```bash
git clone --branch hermes-v1.0.0 --single-branch https://github.com/Beemo95/hermes-lang-ko.git
```

Confirm the target profile's actual `HERMES_HOME` before copying the catalog.

### Verify

```bash
hermes plugins list            # hermes-lang-ko, enabled
hermes config get display.language   # ko
```

## Coverage

| Surface | Source | Status |
| --- | --- | --- |
| CLI, gateway replies, approval prompts | bundled `locales/ko.yaml` | maintained in hermes-agent |
| TUI | bundled `locales/ko.tui.yaml` | maintained in hermes-agent |
| Desktop | this pack, `locales/ko.desktop.yaml` | 5,995 of 6,102 keys on v1.0.0 (98.2%) |

The original upstream 0.2.4 translations were migrated to v1.0.0, and new or changed strings were translated and reviewed. The [fallback inventory](TRANSLATION_FALLBACKS.md) records the 107 omitted keys and reasons. Function-valued entries can be overridden with positional strings; functions requiring different sentences or return types remain in English. Translated functions may differ in number formatting, case conversion, zero-count display and optional punctuation.

Coverage counts base catalog keys, not every visible string. The same pack overrides both classic and redesigned shells, so the existing terminology is shared. Separate plugin catalogs, redesign-only keys absent from the base key list, and hardcoded strings are outside this scope.

`locales/ko.yaml` is intentionally empty: the bundled core catalog already covers it, and the validator requires the file to exist.

## What this plugin does and does not do

- No executable code: `__init__.py` holds only a `register()` that returns immediately. It exists because Desktop's *Install from Git* check requires it beside `plugin.yaml`; the backend registers `locales/` from the manifest before `register()` runs. No JavaScript, no network access, no shell commands, no background processes, no stored credentials.
- Registering the pack never changes `display.language`. You opt in with `hermes config set display.language ko`.
- The install scanner reports `caution` findings for a few UI strings that mention `sudo` passwords or show the official one-line installer command. They are display text copied from the English catalog's meaning, not executable content.

## Updating to a new Hermes version

`locales/ko.desktop.yaml` is the source of truth and is edited directly. When Desktop keys change, align the pack with the target version's key set:

```bash
node tools/sync-keys.mjs --keys <hermes-agent>/locales/_keys.desktop.json --missing missing.txt   # report
node tools/sync-keys.mjs --keys <hermes-agent>/locales/_keys.desktop.json --fix                   # drop stale keys
hermes plugins validate .
```

`missing.txt` lists all keys absent from the pack, including the intentional fallbacks above. Review the English values and translate compatible entries by hand. `--fix` removes older-version keys too; omit it when keeping backward compatibility. Also compare English values with the previous audited revision: a key can stay the same while its meaning changes.

## Translation and attribution

The Korean strings are an independent translation by Dante Labs, prepared with AI assistance from the English Desktop catalog only. Corrections from Korean users are welcome as issues or pull requests.

Releases up to 0.1.1 were generated from the Korean Desktop locale in [NousResearch/hermes-agent#40716](https://github.com/NousResearch/hermes-agent/pull/40716) by [@dalgme](https://github.com/dalgme) and contributors, and keep that attribution. Since 0.2.0 the pack contains none of those strings. This pack does not replace #40716: once Korean ships inside Desktop, the pack will carry only what is still missing, or be retired. See [NOTICE](./NOTICE).

### Korean terminology (v1.0.0)

Before adding translations, compare identical source strings and compound terms with the existing `locales/ko.desktop.yaml`. Use consistent wording for the same concept, while preserving identifiers, commands, variables and brand names. The canonical glossary is in [README.ko.md](README.ko.md#한국어-용어-기준-v100). Use 메인 에이전트 / 메인 모델 for main agent / main model, and 빠르게 / 초고속 for Fast / Ultrafast model speed options. For example, default profile is 기본 프로필, connector is 커넥터, provider is 제공업체, toolset is 도구 모음, and chat is 채팅 (conversation is 대화). Keep the actual profile ID `"default"`, authentication sessions, command syntax and product names distinct. Do not replace different senses of a word mechanically (e.g. Off as a state versus an action).

## License

[MIT](./LICENSE)

---
Built by [Dante Labs](https://dante-labs.com) · [YouTube @dante-labs](https://youtube.com/@dante-labs) · [dante@dante-labs.com](mailto:dante@dante-labs.com) · [Discord](https://discord.com/invite/rXyy5e9ujs) · [Buy Me a Coffee](https://buymeacoffee.com/dante.labs)
