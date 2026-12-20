# BotHelper

Your Mac, ready for your agent.

BotHelper is a small menu bar app for macOS 14 or later. It lets a desktop or command line agent control parts of your Mac, only when you turn those switches on.

Built for Grok Bot, Cursor, and local AI agents on macOS.

Get BotHelper: https://ligonista3.gumroad.com/l/twacwof

## What it does

- Native Swift control of Safari and Messages, plus opening Cursor and reading on-screen text.
- Up to 20 steps in one compact batch command.
- Click buttons and page elements by name instead of stepping through menus.
- A soft purple glow at the screen edge shows when an agent is active.

## How it works

- Written in pure Swift with Apple system frameworks only. No third-party dependencies.
- Commands arrive over a local-only Unix socket set to mode 0600. No TCP or UDP listeners, no cloud relay.
- Any agent or script that can run a terminal command on the Mac can call it:

      BotHelper call '{"cmd":"status"}'

- Batch example:

      BotHelper call '{"cmd":"batch","steps":[{"cmd":"glow.start"},{"cmd":"safari.open","url":"https://example.com"},{"cmd":"safari.state"},{"cmd":"glow.stop"}]}'

## You hold the switches

- Switches: Screen, Keyboard and mouse, Safari, Messages, Other apps. Every switch starts off.
- BotHelper needs Accessibility, Screen Recording, and Automation permissions, which you grant yourself in System Settings.
- Choose Turn Off Agent Access in the window or the menu bar menu at any time.
- BotHelper collects no telemetry and does not send your data anywhere.

## Requirements

- macOS 14 or later.
- The prebuilt app is for Apple Silicon (arm64). Intel Macs can build from the $49 source tier.
- BotHelper is not signed with an Apple Developer ID. On first open, go to System Settings > Privacy & Security and click Open Anyway.

## Pricing (one-time purchase, no subscription)

| Tier | Price | Includes |
| --- | --- | --- |
| Early Access | $19 | Prebuilt Apple Silicon app, setup guide and CLI docs. Limited to the first 25 buyers. |
| Standard | $29 | Prebuilt Apple Silicon app, setup guide and CLI docs. |
| With Source Code | $49 | Everything in Standard, plus the full Swift source to build on Intel Macs or customize. |

Includes any v1.x bug-fix releases published; no update schedule is promised.

Buy: https://ligonista3.gumroad.com/l/twacwof

## Support

Sold by Josh Ligon. Support: jlchiefofstaff@mail.grokbot.com

Independent macOS utility. Not affiliated with Apple, Cursor, or xAI.
