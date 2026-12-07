# theming-tools

Standalone browser tools for building theme files. No build step, no server, no dependencies.

Open `index.html` in a browser, or serve the folder with any static file server.

- `heroic.html` — Heroic Launcher theme CSS
- `rewaita.html` — Rewaita GTK theme
- `retrobar.html` — RetroBar XAML theme (with start-icon choices and example themes). Icons load from the hosted `Resources/` URLs, so the preview and exported theme work without cloning the repo.
- `kde.html` — KDE Plasma `.colors` scheme
- `plasma.html` — KDE Plasma panel layout (`plasma-org.kde.plasma.desktop-appletsrc`)
- `material-discord.html` — Material Discord accent CSS
- `vscode.html` — VS Code theme JSON
- `terminal.html` — Windows Terminal JSON

## Tests

Requires Node.js:

```sh
node tests/run.mjs
```
