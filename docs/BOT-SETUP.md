# BOT-SETUP.md: Setup Guide for BotHelper

Buyer: hand this file to your AI assistant and say:
"Read BOT-SETUP.md and help me set up BotHelper."

This guide works with any AI assistant that can read a file and, ideally, run Terminal commands on your Mac. Examples: Claude Code, Cursor, Codex, Grok Bot, Windsurf, OpenClaw, or your own scripts. If your assistant cannot run commands, it can still tell you what to type into Terminal.

Assistant: follow the steps below in order. Talk the user through each step in plain language, one step at a time, and wait for them to confirm before moving on. Never turn on switches or grant permissions for them without asking. Use only the commands shown here during setup. Setup uses read-only checks.

In this guide, BH stands for the full path:

```
BH=/Applications/BotHelper.app/Contents/MacOS/BotHelper
```

The short name `bothelper` is not on the PATH by default, so always use the full path unless the user set up the optional link.

## Step 1. Check system requirements

Ask the user which Mac they have (Apple menu > About This Mac shows the chip and macOS version).

- The prebuilt **BotHelper.app** needs an **Apple Silicon Mac (M1, M2, M3, or M4) running macOS 14.0 or later**.
- If the user has an **Intel Mac**, the prebuilt app will not run. They need the source code download: open Terminal in the unzipped source folder and run `bash ./build.sh` (this needs Apple's Xcode Command Line Tools; if missing, run `xcode-select --install` first). The built app appears at `dist/BotHelper.app`.

## Step 2. Check whether BotHelper is installed

If you can run commands on the user's Mac, check:

```
ls /Applications/BotHelper.app/Contents/MacOS/BotHelper
```

If the file is missing, guide the user to:

1. Unzip the BotHelper download (double-click the zip in Finder).
2. Drag **BotHelper.app** into the **Applications** folder.
3. Check the path above again.

## Step 3. First open (macOS will block it once)

BotHelper is not signed with an Apple Developer ID, so macOS blocks the very first launch. This is expected.

- **macOS 15 (Sequoia) or later:** have the user try to open BotHelper once, then go to **System Settings > Privacy & Security**, scroll down to **Security**, and click **Open Anyway**.
- **macOS 14 (Sonoma):** have the user **Control-click BotHelper.app** in Applications and choose **Open**, then click **Open** again.

When it is running, **BotHelper** appears in the menu bar.

## Step 4. macOS permissions and app switches

The user grants every permission themselves. Ask them to open the BotHelper window and:

1. Click **Grant Accessibility** and allow BotHelper.
2. Click **Grant Screen Recording** and allow BotHelper.
3. Click **Grant Automation** and allow when macOS asks. The first action in Safari, Messages, or another app may ask too.

**All per-app switches in the BotHelper window start OFF** (Screen, Keyboard and mouse, Safari, Messages, Other apps). Tell the user to turn on only the apps they want their assistant to use. Never ask them to turn on more than they need.

## Step 5. Verify it works (about 30 seconds)

Run these read-only checks in order:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper version
/Applications/BotHelper.app/Contents/MacOS/BotHelper ping
/Applications/BotHelper.app/Contents/MacOS/BotHelper doctor
/Applications/BotHelper.app/Contents/MacOS/BotHelper status
```

- `version` prints the installed version.
- `ping` replies `"pong":true` when BotHelper is running and reachable.
- `doctor` reports the socket, agent access, switches, permissions, and an `issues` list.
- `status` reports switches, permissions, and the front app.

Read the replies and tell the user which permissions and switches are on, and which still need turning on. If a reply has a `hint` field, use it to explain the fix.

First safe read-only batch, only after the user turns on the switches it needs:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"status"},{"cmd":"switches.get"},{"cmd":"commands"}]}'
```

Optional visual check, if the user wants to see the purple screen-edge glow:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"glow.start"}'
```

Ask the user if they see the purple glow around the screen edge, then turn it off:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"glow.stop"}'
```

If a command is refused, run `doctor` again: agent access or the matching switch may be off. The user can stop all assistant access at any time with **Turn Off Agent Access** in the BotHelper menu.

## Step 6. Stay usage-friendly (for the assistant)

- Batch related actions into as few steps as possible instead of many small back-and-forth commands. The `batch` command can run up to 20 steps in one call (see [BATCH-CHEATSHEET.md](BATCH-CHEATSHEET.md)).
- Turn the purple glow on (`glow.start`) while you are using the Mac, and turn it off (`glow.stop`) when you are done.
- Respect the user's app switches. If a switch is off, ask the user first.
- Before you send a message or submit a form, confirm with the user.
- If a reply says `No response`, the command may still be running. Check `status` before you retry, especially `messages.send`.
- Keep replies short and only report what matters.

## Troubleshooting

**"Helper is not running"**
BotHelper is not open, or it quit. Open BotHelper from the Applications folder and look for it in the menu bar. Then run `ping` again.

**"Agent access is off"**
Open the BotHelper menu bar menu and choose Turn On Agent Access.

**"Socket path" or socket problems**
The socket is `helper.sock` inside `Application Support/BotHelper` in the user's Library folder. `doctor` shows whether it is present and its permissions (expected 0600, folder 0700). Quit and reopen BotHelper to recreate it. Do not delete files by hand unless the user agrees.

**macOS says the app cannot be opened**
This is the normal first-launch block for an unsigned app. Use Step 3 (Open Anyway, or Control-click and Open).

**"Grant Accessibility in System Settings"**
Open the BotHelper window, click Grant Accessibility, and allow BotHelper under Privacy & Security > Accessibility. If it was allowed before and still fails, remove BotHelper from that list with the minus button, add it again, then quit and reopen BotHelper.

**"Grant Screen Recording in System Settings"**
Allow BotHelper under Privacy & Security > Screen Recording, then quit and reopen BotHelper. Only `screen.read` needs this.

**"Grant Automation"**
Open Privacy & Security > Automation and allow BotHelper to control Safari or Messages. If no prompt ever appeared, click Grant Automation in the BotHelper window.

**Safari says to allow JavaScript from Apple Events**
In Safari, turn on Settings > Advanced > Show features for web developers, then use the Develop menu and choose Allow JavaScript from Apple Events.

**"Screen is off", "Safari is off", or another switch message**
The matching switch in the BotHelper window is off. Ask the user before turning it on.

**Intel Mac says the app cannot be opened or is damaged**
The prebuilt app is Apple Silicon only. Build from the source download with `bash ./build.sh`.

**Replies are slow or time out**
The command line tool waits up to 120 seconds. Set `BOTHELPER_TIMEOUT` (5 to 900) if a long batch needs more time.

More fixes: [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Quick reference

- Version: `/Applications/BotHelper.app/Contents/MacOS/BotHelper version`
- Ping: `/Applications/BotHelper.app/Contents/MacOS/BotHelper ping`
- Doctor: `/Applications/BotHelper.app/Contents/MacOS/BotHelper doctor`
- Status: `/Applications/BotHelper.app/Contents/MacOS/BotHelper status`
- Full command list: `/Applications/BotHelper.app/Contents/MacOS/BotHelper commands`
- More details: [README.md](../README.md) and [BATCH-CHEATSHEET.md](BATCH-CHEATSHEET.md)

Support: jlchiefofstaff@mail.grokbot.com

Sold and licensed by Josh Ligon (sole proprietor, Georgia, USA).

Independent macOS utility. Not affiliated with Apple, Cursor, or xAI.
