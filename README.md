# BotHelper

Your Mac, ready for your agent.

BotHelper v1.3.0 is a small menu bar app for macOS 14 or later. It lets a desktop or command line agent control parts of your Mac, only when you turn those switches on.

This public repository is the free documentation and distribution showcase. The app itself is a one-time purchase on Gumroad.

Get BotHelper: https://ligonista3.gumroad.com/l/twacwof

## Why BotHelper

Agents that drive a Mac with brittle hacks tend to fail in the same places: a remote relay, a wide-open local port, silent background control, or a pile of one-off scripts that break after a macOS update.

BotHelper keeps the control path local and visible:

- **Local Unix socket.** Commands arrive over a local-only Unix socket. The socket folder is private to your Mac user account (`0700`) and the socket file is `0600`. There is no cloud relay and no open TCP or UDP port.
- **Opt-in switches.** Screen, Keyboard and mouse, Safari, Messages, and Other apps all start **off**. You turn on only what you want. **Turn Off Agent Access** stops every assistant at once.
- **Purple screen glow.** While an agent runs commands, a purple glow shows on the screen edge so you can see that something is driving the Mac. `glow.start` keeps it on for a session. `glow.stop` turns it off. Uncheck **Screen Glow** to disable the feature.

You grant Accessibility, Screen Recording, and Automation yourself. BotHelper collects no telemetry and does not store passwords or payment cards.

## What it does

- Native Swift control of Safari, Messages, and other allowed apps.
- Read on-screen text, click buttons by name, and type or scroll when the matching switch is on.
- Up to 20 steps in one compact `batch` command.
- Short CLI checks: `version`, `ping`, `doctor`, `status`, `commands`, and `help`.
- Failed replies keep the same `error` text as earlier versions and may add a `hint` that says how to fix the problem.

## 30-second CLI check

Install BotHelper, open it, then run:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper version
/Applications/BotHelper.app/Contents/MacOS/BotHelper ping
/Applications/BotHelper.app/Contents/MacOS/BotHelper doctor
/Applications/BotHelper.app/Contents/MacOS/BotHelper status
```

- `version` prints the installed version.
- `ping` replies `"pong":true` when BotHelper is running and reachable.
- `doctor` is read only. It checks the local socket, agent access, switches, and permissions, and lists what still needs attention.
- `status` reports switches, permissions, and the front app.

Every reply is one line of JSON. If a reply includes `hint`, use that text as the next fix.

Hand setup to your assistant with [docs/BOT-SETUP.md](docs/BOT-SETUP.md).

## Works with any AI assistant

Any assistant or script that can run a Terminal command on the Mac can call BotHelper. That includes:

- Claude Code
- Cursor
- Codex
- Grok Bot
- Windsurf
- OpenClaw
- Shell scripts and your own tools

Give the assistant the full path:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"status"}'
```

Use `call -` to send JSON on stdin. Optional short name, after you create the link once:

```
sudo ln -sf /Applications/BotHelper.app/Contents/MacOS/BotHelper /usr/local/bin/bothelper
```

The short name `bothelper` is not on the PATH by default.

## How to call it

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"status"},{"cmd":"switches.get"},{"cmd":"commands"}]}'
```

`batch` runs up to 20 steps in order. It stops at the first error unless you set `stop_on_error` to false. Nested `batch` is refused. See [docs/BATCH-CHEATSHEET.md](docs/BATCH-CHEATSHEET.md) and [docs/COOKBOOK.md](docs/COOKBOOK.md).

The command line tool waits up to 120 seconds for a reply. Set `BOTHELPER_TIMEOUT` to a number of seconds from 5 to 900 when a long batch needs more time.

## You hold the switches

1. Click **Grant Accessibility** and allow BotHelper.
2. Click **Grant Screen Recording** and allow BotHelper.
3. Click **Grant Automation**. The first Safari, Messages, or other app action may ask too.

Switches: Screen, Keyboard and mouse, Safari, Messages, Other apps. Every switch starts off.

Choose **Turn Off Agent Access** in the window or the menu bar menu at any time.

## Requirements

- macOS 14.0 or later.
- The prebuilt **BotHelper.app** requires an **Apple Silicon Mac (M1/M2/M3/M4)**. It will not run on an Intel Mac.
- Intel Mac users can build a native binary from the With Source Code tier.

## First launch (Gatekeeper)

BotHelper is not signed with an Apple Developer ID or notarized by Apple, so macOS will block the first launch.

- On macOS 15 (Sequoia) and later: try opening BotHelper once, then go to System Settings > Privacy & Security, scroll to Security, and click **Open Anyway**.
- On macOS 14 (Sonoma): Control-click BotHelper.app and choose **Open**.

Full permission and socket fixes are in [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Pricing (one-time purchase, no subscription)

| Tier | Price | Includes |
| --- | --- | --- |
| Early Access | $19 | Prebuilt Apple Silicon app, setup guide and CLI docs. Limited to the first 25 buyers. |
| Standard | $29 | Prebuilt Apple Silicon app, setup guide and CLI docs. |
| With Source Code | $49 | Everything in Standard, plus the full Swift source to build on Intel Macs or customize. |

Includes any v1.x bug-fix releases published; no update schedule is promised.

Buy: https://ligonista3.gumroad.com/l/twacwof

This public repo contains documentation, examples, JSON batch recipes, troubleshooting, and community templates. It does not contain the paid app binary or the With Source Code distribution.

## Docs

- [docs/BOT-SETUP.md](docs/BOT-SETUP.md): hand this file to your AI assistant for setup
- [docs/BATCH-CHEATSHEET.md](docs/BATCH-CHEATSHEET.md): commands, batch rules, filters
- [docs/COOKBOOK.md](docs/COOKBOOK.md): copy-paste JSON batch recipes
- [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md): Gatekeeper, permissions, socket, timeouts
- [docs/RELEASE-NOTES.md](docs/RELEASE-NOTES.md): BotHelper v1.3.0 notes

## Support

Sold and licensed by Josh Ligon (sole proprietor, Georgia, USA).

Support / legal inquiries: jlchiefofstaff@mail.grokbot.com

Independent macOS utility. Not affiliated with Apple, Cursor, or xAI.
