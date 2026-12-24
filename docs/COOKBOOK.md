# BotHelper Cookbook

Copy-paste JSON batches for BotHelper v1.3.0. Every recipe uses a documented command from [BATCH-CHEATSHEET.md](BATCH-CHEATSHEET.md). Run `commands` on your installed app if you need the live argument list for a specific call.

Call BotHelper with the full path:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"status"}'
```

Send JSON on stdin with `call -`. Keep agent access on, and turn on only the switches a recipe needs. Confirm with the user before you send a message or submit a form.

## How to read a reply

Every reply is one line of JSON.

Success:

```
{"ok":true}
```

Failure in v1.3 may include `hint`:

```
{"ok":false,"error":"Safari is off","hint":"Turn on the Safari switch in the BotHelper window."}
```

The `error` text stays the same as earlier versions. Use `hint` as the next fix. If a reply says `No response`, the command may still be running. Check `status` before you retry, especially `messages.send`.

A `batch` reply includes `ok`, `results`, and `stopped`. Each result includes `step`, starting at 0.

## Recipe 1. 30-second health check

No switches required for these read-only checks. `doctor` still reports which switches and permissions need attention.

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper version
/Applications/BotHelper.app/Contents/MacOS/BotHelper ping
/Applications/BotHelper.app/Contents/MacOS/BotHelper doctor
/Applications/BotHelper.app/Contents/MacOS/BotHelper status
```

Same checks as one batch:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"version"},{"cmd":"ping"},{"cmd":"doctor"},{"cmd":"status"}]}'
```

If `doctor` lists issues, fix those before you run action commands.

## Recipe 2. Read-only inventory

Use this after setup to see switches and the live command list.

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"status"},{"cmd":"switches.get"},{"cmd":"commands"},{"cmd":"glow.status"}]}'
```

## Recipe 3. Safari page check

Needs the Safari switch. `safari.open` takes `url`.

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"glow.start"},{"cmd":"safari.open","url":"https://example.com"},{"cmd":"safari.state"},{"cmd":"safari.elements","filter":"button","limit":20,"dedupe":true},{"cmd":"glow.stop"}]}'
```

`safari.elements` accepts `filter`, `limit`, and `dedupe`. Use the returned names with `safari.click_text` after you confirm the target with the user.

If Safari asks you to allow JavaScript from Apple Events, follow [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Recipe 4. Read the screen or the front app

`screen.read` needs the Screen switch and Screen Recording. `app.text` reads text from the front app.

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"screen.read","limit":40,"contains":"Save"},{"cmd":"app.text","limit":40}]}'
```

`app.text`, `screen.read`, and `messages.read` accept `limit` and `contains`.

## Recipe 5. Find a button by name

`ui.elements` accepts `filter`, `limit`, and `dedupe`. `ui.click_text` clicks a button by name.

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"ui.elements","filter":"button","limit":25,"dedupe":true}'
```

After the user confirms the button name, click it with `ui.click_text`. Run `commands` if you need the argument names for that click.

## Recipe 6. Messages read

Needs the Messages switch. Confirm with the user before `messages.send`.

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"messages.read","limit":10,"contains":"invoice"}'
```

If a send times out, run `status` and `messages.read` before you send again.

## Recipe 7. Open an allowed app

Needs the Other apps switch.

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"apps.list"},{"cmd":"status"}]}'
```

Use `apps.open` only for an app the user asked you to open. Run `commands` for the argument names.

## Recipe 8. Purple glow for a session

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"glow.start"}'
```

Do the work, then:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"glow.stop"}'
```

`glow.preview` shows the glow once. `glow.status` reports whether it is on. Uncheck **Screen Glow** in BotHelper to turn the feature off.

## Recipe 9. Keep going after a failed step

`stop_on_error` defaults to true. Set it to false when later read-only steps should still run.

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","stop_on_error":false,"steps":[{"cmd":"safari.state"},{"cmd":"status"},{"cmd":"doctor"}]}'
```

If Safari is off, step 0 fails, and `status` plus `doctor` still run. Nested `batch` is refused.

## Recipe 10. Handle a switch or permission error

1. Run the command.
2. If `ok` is false, read `error` and `hint`.
3. Run `doctor`.
4. Ask the user to turn on the matching switch or grant the permission named in `hint`.
5. Retry the original command.

Example when Safari is off:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"safari.state"}'
/Applications/BotHelper.app/Contents/MacOS/BotHelper doctor
```

Do not try to work around an off switch.

## Recipe 11. Long batches and BOTHELPER_TIMEOUT

The command line tool waits up to 120 seconds. Set `BOTHELPER_TIMEOUT` to a number of seconds from 5 to 900.

```
BOTHELPER_TIMEOUT=300 /Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"glow.start"},{"cmd":"safari.open","url":"https://example.com"},{"cmd":"safari.state"},{"cmd":"safari.elements","limit":30},{"cmd":"screen.read","limit":40},{"cmd":"glow.stop"}]}'
```

If you still see `No response`, raise the timeout only after `status` shows the previous command finished.

## Recipe 12. JSON on stdin

Useful when a shell script builds the payload.

```
printf '%s\n' '{"cmd":"batch","steps":[{"cmd":"ping"},{"cmd":"status"}]}' | /Applications/BotHelper.app/Contents/MacOS/BotHelper call -
```

## Recipe 13. Agent session template

A compact session an assistant can reuse:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"doctor"},{"cmd":"glow.start"},{"cmd":"status"},{"cmd":"safari.open","url":"https://example.com"},{"cmd":"safari.state"},{"cmd":"safari.elements","filter":"link","limit":15,"dedupe":true},{"cmd":"glow.stop"}]}'
```

Stay within 20 steps. Turn the glow off when the session ends.

## Safety reminders

- Every per-app switch starts off. Ask before you request a switch.
- Batch related actions. Prefer one `batch` over many small calls.
- Confirm before `messages.send` or any form submit.
- Choose **Turn Off Agent Access** to stop every assistant.

Support: jlchiefofstaff@mail.grokbot.com
