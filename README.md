# tools

Small static web helpers, served by GitHub Pages at https://darkbind.github.io/tools/.
One folder per tool.

## open

`https://darkbind.github.io/tools/open/#vault=<vault>&file=<url-encoded note path>`

Turns a plain https link (clickable in apps that only link http/https, e.g. Google Tasks)
into an `obsidian://open?...` link. The part after `#` is never sent to the server,
so note paths stay in the browser. If the automatic redirect is blocked, tap the button.

## time

`https://darkbind.github.io/tools/time/` - **Tap Time**, one-tap time tracking with NFC tags (Android, Chrome).

- Each tag holds a URL with its own settings: `?a=<title>&type=<type>&max=<minutes>` (max default 480).
  A STOP tag holds `?stop`.
- Tap an activity tag: the running activity stops, the new one starts (same tag again does nothing).
  Tap a STOP tag: whatever runs stops. An activity longer than its max is cut at the max.
- Entries stay in the phone (localStorage) until **Sync** puts them into a Google Calendar
  "Time tracking" that the app creates itself (scope `calendar.app.created`). Event id = entry id, so no duplicates.
- Tag writer: `/tools/time/#write` (Web NFC, Chrome on Android). Install via "Add to home screen", works offline.
- Setup: put the Google OAuth Web client ID into `CLIENT_ID` in `time/index.html`.

