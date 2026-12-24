# BotHelper Troubleshooting

Search this page for the error text or the permission name. Start with the 30-second checks:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper version
/Applications/BotHelper.app/Contents/MacOS/BotHelper ping
/Applications/BotHelper.app/Contents/MacOS/BotHelper doctor
/Applications/BotHelper.app/Contents/MacOS/BotHelper status
```

`doctor` is read only. It reports the local socket, agent access, switches, permissions, and an `issues` list. If a reply includes `hint`, follow that fix first.

## Gatekeeper: first launch is blocked

BotHelper is not signed with an Apple Developer ID or notarized by Apple, so macOS blocks the first launch. This is expected.

**macOS 15 (Sequoia) or later**

1. Try to open BotHelper once.
2. Open System Settings > Privacy & Security.
3. Scroll to Security and click **Open Anyway**.

**macOS 14 (Sonoma)**

1. Control-click BotHelper.app in Applications.
2. Choose **Open**.
3. Click **Open** again.

When BotHelper is running, it appears in the menu bar.

**Intel Mac says the app cannot be opened or is damaged**

The prebuilt app is Apple Silicon only (M1/M2/M3/M4) and needs macOS 14.0 or later. Intel Macs use the With Source Code tier: open Terminal in the source folder and run `bash ./build.sh`.

## Helper is not running

BotHelper is closed or quit. Open BotHelper from the Applications folder, look for it in the menu bar, then run `ping` again.

## Agent access is off

Open the BotHelper menu bar menu and choose **Turn On Agent Access**. The user can stop every assistant with **Turn Off Agent Access**.

## Accessibility

`input.click`, `input.type`, `input.scroll`, `input.key`, and related UI actions need Accessibility.

1. Open the BotHelper window.
2. Click **Grant Accessibility**.
3. Allow BotHelper under System Settings > Privacy & Security > Accessibility.

If BotHelper was allowed before and still fails:

1. Remove BotHelper from the Accessibility list with the minus button.
2. Add it again and allow it.
3. Quit and reopen BotHelper.
4. Run `doctor`.

The Keyboard and mouse switch must also be on for keyboard and mouse commands.

## Screen Recording

Only `screen.read` needs Screen Recording.

1. Open the BotHelper window.
2. Click **Grant Screen Recording**.
3. Allow BotHelper under System Settings > Privacy & Security > Screen Recording.
4. Quit and reopen BotHelper.
5. Turn on the Screen switch if `doctor` or the reply says Screen is off.

## Automation

Safari, Messages, and other app control need Automation.

1. Click **Grant Automation** in the BotHelper window.
2. Allow BotHelper when macOS asks.
3. The first Safari, Messages, or other app action may ask too. Allow it.
4. If a prompt never appeared, open System Settings > Privacy & Security > Automation and allow BotHelper to control Safari or Messages.

The matching switch (Safari, Messages, or Other apps) must also be on.

## Safari: Allow JavaScript from Apple Events

Safari page commands need this setting:

1. In Safari, open Settings > Advanced.
2. Turn on **Show features for web developers**.
3. Open the Develop menu.
4. Choose **Allow JavaScript from Apple Events**.

Then run `safari.state` again.

## Switches: Screen is off, Safari is off, and similar

All per-app switches start OFF: Screen, Keyboard and mouse, Safari, Messages, Other apps.

If a reply says a switch is off, ask the user before turning it on. Do not work around an off switch.

## Socket permissions

The local socket lives in the user's Library folder under `Application Support/BotHelper`. The folder is private to that Mac user account (`0700`) and the socket file is `0600`. The socket file name is `helper.sock`.

`doctor` shows whether the socket is present and its permissions.

If the socket is missing or the permissions look wrong:

1. Quit BotHelper.
2. Open BotHelper again so it recreates the socket.
3. Run `doctor` and `ping`.

Do not delete files by hand unless the user agrees. Stale sockets are removed when BotHelper starts and quits.

## Timeouts and No response

The command line tool waits up to 120 seconds for a reply. Slow page loads and long batches can need more time.

Set `BOTHELPER_TIMEOUT` to a number of seconds from 5 to 900:

```
BOTHELPER_TIMEOUT=300 /Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"safari.open","url":"https://example.com"},{"cmd":"safari.state"}]}'
```

If a reply says `No response`, the command may still be running. Check `status` before you retry, especially `messages.send`.

## BotHelper is busy

Too many waiting clients get a clear "BotHelper is busy" reply. Wait, then retry one command or one batch. Prefer `batch` over many parallel calls.

## Commands refused after setup

1. Run `doctor`.
2. Confirm BotHelper is in the menu bar.
3. Confirm agent access is on.
4. Confirm the matching switch is on.
5. Confirm the matching macOS permission is granted.
6. Retry with the full path: `/Applications/BotHelper.app/Contents/MacOS/BotHelper`.

The short name `bothelper` works only after this optional link:

```
sudo ln -sf /Applications/BotHelper.app/Contents/MacOS/BotHelper /usr/local/bin/bothelper
```

## Still stuck

Email jlchiefofstaff@mail.grokbot.com and include:

- macOS version
- Chip (Apple Silicon or Intel)
- Output of `doctor` with secrets redacted
- The command you ran and the JSON reply

Sold and licensed by Josh Ligon (sole proprietor, Georgia, USA).

Independent macOS utility. Not affiliated with Apple, Cursor, or xAI.
