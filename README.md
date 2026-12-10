# tools

Small static web helpers, served by GitHub Pages at https://darkbind.github.io/tools/.
One folder per tool.

## open

`https://darkbind.github.io/tools/open/#vault=<vault>&file=<url-encoded note path>`

Turns a plain https link (clickable in apps that only link http/https, e.g. Google Tasks)
into an `obsidian://open?...` link. The part after `#` is never sent to the server,
so note paths stay in the browser. If the automatic redirect is blocked, tap the button.
