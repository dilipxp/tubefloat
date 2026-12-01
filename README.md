# TubeFloat

A video-only YouTube window that floats on top of VS Code (or anything else), so you can watch while you work.

- Paste any YouTube link: `watch`, `youtu.be`, Shorts, live, playlists, and timestamps (`&t=1m30s`).
- **Float on top** uses the Document Picture-in-Picture API (Chrome / Edge 116+), so the window stays above every other window.
- **Popup window** is a plain window with no tabs or address bar, for browsers without Float on top.
- Size presets from Tiny (320×180) to Phone (270×480); drag a corner to resize to anything. Shorts pick the tall phone size automatically.
- Remembers your last 6 links.

## Run

Needs [Node.js](https://nodejs.org/). No dependencies to install.

```
start.bat
```

or

```
node server.js
```

It serves the page at `http://localhost:5178` and opens it in your browser. YouTube refuses to play embeds on pages opened as local files, which is why it needs this tiny server.

Set `PORT` to use a different port, or `NO_OPEN=1` to skip opening the browser.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The page where you paste a link and pick a size |
| `player.html` | The video-only window |
| `server.js` | Zero-dependency static server |
| `start.bat` | Double-click launcher for Windows |
