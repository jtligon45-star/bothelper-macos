# BotHelper v1.3.0 Release Notes

Independent macOS utility. Not affiliated with Apple, Cursor, or xAI.

## New in v1.3.0

- New command line shortcuts: `status`, `ping`, `doctor`, `commands`, `version`, and `help`. The `call` command works exactly as before.
- `doctor` is a read-only health check. It reports the local socket, agent access, switches, permissions, and a list of issues with fixes.
- `ping`, `version`, and `status` report the app version.
- Failed replies can now include a `hint` field that says how to fix the problem. The `error` text is unchanged.
- Batch results now include a `step` number.
- The command line tool waits up to 120 seconds for a reply instead of 8, so slow page loads and long batches no longer report "No response" while the command is still running. Set `BOTHELPER_TIMEOUT` to change it.
- If BotHelper is not running or agent access is off, `doctor` and `status` still print a JSON reply with a hint.

## Reliability and security

- A client that connects and sends data very slowly can no longer hold up other requests. Requests now have an overall 10 second read limit.
- Too many waiting clients now get a clear "BotHelper is busy" reply.
- The socket file is private from the moment it is created, and stale sockets are removed on start and quit.
- A client that disconnects early can no longer stop BotHelper.
- Fixed two crashes: an out-of-range `input.scroll` value, and a non-number `glow.start` timeout.
- `build.sh` supports `--arch arm64|x86_64|universal` and `--no-sign`, checks for the Xcode Command Line Tools, and prints install steps.

## Docs

- BOT-SETUP.md now works with any AI assistant and adds 30 second checks and a troubleshooting section.

## Unchanged

- Native Swift control of Safari, Messages, and other allowed apps.
- The `batch` command runs up to 20 steps in one call.
- Runs over a local-only Unix socket. No cloud relay, no open ports.
- Every per-app switch starts off. You turn on only what you want.
- A soft purple glow at the screen edge shows when an agent is active.

Sold and licensed by Josh Ligon (sole proprietor, Georgia, USA).

Support / legal inquiries: jlchiefofstaff@mail.grokbot.com
