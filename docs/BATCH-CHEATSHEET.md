# BotHelper Batch Command Cheat Sheet

Call BotHelper from Terminal using the full path:

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"status"}'
```

Short forms (v1.3): `status`, `ping`, `doctor`, `commands`, `version`, `help`.

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper doctor
```

Optional short command: run this once, then use `bothelper call ...`:

```
sudo ln -sf /Applications/BotHelper.app/Contents/MacOS/BotHelper /usr/local/bin/bothelper
```

Every command needs agent access turned on, and the matching switch turned on. All per-app switches start OFF in the BotHelper window.

## Commands

- `status`: access, version, switches, permissions, and front app
- `commands`: list of commands
- `switches.get`: switch states
- `ping`: replies pong and the version (v1.3)
- `version`: app version and build (v1.3)
- `doctor`: read-only check of socket, access, switches, permissions, and issues (v1.3)
- `help`: short command line help (v1.3)
- `screen.read`: read on-screen text (Screen switch)
- `app.text`: read text from the front app
- `input.click`, `input.type`, `input.scroll`, `input.key`: keyboard and mouse (Keyboard and mouse switch)
- `safari.open`, `safari.click`, `safari.type`, `safari.set_text`, `safari.scroll`, `safari.key`, `safari.elements`, `safari.state`, `safari.click_text`: Safari (Safari switch)
- `ui.elements`, `ui.click_text`: find and click buttons by name
- `messages.read`, `messages.send`: Messages (Messages switch)
- `apps.list`, `apps.open`: allowed apps (Other apps switch)
- `glow.preview`, `glow.start`, `glow.stop`, `glow.status`: purple screen glow
- `batch`: run steps in order

## Batch example

```
/Applications/BotHelper.app/Contents/MacOS/BotHelper call '{"cmd":"batch","steps":[{"cmd":"glow.start"},{"cmd":"safari.open","url":"https://example.com"},{"cmd":"safari.state"},{"cmd":"glow.stop"}]}'
```

- `steps`: up to 20 command objects
- `stop_on_error`: defaults to true
- Nested `batch` is refused
- Reply: `ok`, `results`, and `stopped`
- Each result includes `step`, its position in the batch starting at 0 (v1.3)

## Errors and hints

A failed reply looks like `{"ok":false,"error":"Safari is off"}`. In v1.3 it may also include `hint` with the fix. The `error` text is unchanged from earlier versions.

## Read filters

`app.text`, `screen.read`, and `messages.read` accept `limit` and `contains`.

`safari.elements` and `ui.elements` accept `filter`, `limit`, and `dedupe`.

## Timeout

The command line tool waits up to 120 seconds for a reply. Set `BOTHELPER_TIMEOUT` to a number of seconds from 5 to 900.

Copy-paste recipes: [COOKBOOK.md](COOKBOOK.md).
