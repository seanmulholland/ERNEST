# PRD: Embed Mode (`?monitor=false`)

**Project:** ERNEST
**Feature:** URL flag that removes the Sony CRT monitor so ERNEST can be embedded in an iframe
**Status:** Complete
**Date:** 2026-12-29

---

## Overview

`?monitor=false` removes the TV chassis and lets the ERNEST screen fill the viewport. Any other value, or no flag, leaves the site unchanged.

| Removed | Kept |
|---------|------|
| TV chassis, bezel, rounded screen corners | Three.js shader effects (BadTV, RGB shift, film, static) |
| Button bar (Menu, About, Degauss, Power) | CSS scanlines, scan bar, flicker |
| Gradient page background | Chat, popups, taskbar, `?` / `D` / `ESC` / `Y` / `N` keys |
| 20-minute auto-reload | 15s inactivity reset |

## Implementation

- **`index.html`**: an inline script in the head adds `no-monitor` to `<html>` before first paint. The 20-minute reload moved from a `<meta>` tag into this script so it only runs without the flag.
- **`style/style.css`**: all overrides are scoped under `.no-monitor`. The renderer and overlay already size to `#screen-content`, so no other JS changes are needed.
- **Touch devices**: the on-screen keys become a single row in a strip below the screen (`--touch-strip`) so they never cover the chat.

## Embedding

```html
<iframe src="https://ernest.seanmulholland.com/?monitor=false"
        allow="camera" title="ERNEST"></iframe>
```

- `allow="camera"` is required for a cross-origin iframe; without it the browser blocks the webcam.
- Use a 4:3 iframe. Wider shapes leave black sides and can clip popups.
- Focus the iframe on open, or keyboard input won't register until it is clicked.
- Remove the iframe on close rather than hiding it, so the webcam is released.
- The host page doesn't receive key presses while the iframe has focus. `ESC` restarts ERNEST, so the host needs its own close button.
