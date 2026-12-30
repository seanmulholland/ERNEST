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
| Gradient page background | Chat, popups, taskbar, `?` / `D` / `Y` / `N` keys (`ESC` and `R` change when embedded, see below) |
| 20-minute auto-reload | 15s inactivity reset |

## Implementation

- **`index.html`**: an inline script in the head adds `no-monitor` to `<html>` before first paint. The 20-minute reload moved from a `<meta>` tag into this script so it only runs without the flag.
- **`style/style.css`**: all overrides are scoped under `.no-monitor`. The renderer and overlay already size to `#screen-content`, so layout needs no other JS changes.
- **Touch devices**: the on-screen keys become a single row in a strip below the screen (`--touch-strip`) so they never cover the chat.

- **`js/variables.js`**: `isEmbedded()` is true only when `<html>` has `no-monitor` and `window.parent !== window`. `restartEmbedded()` is shared by the `R` key and the on-screen `R` key.

## Keys

| Key | Embedded (flag + iframe) | Otherwise (no flag, or flag opened directly in a tab) |
|-----|--------------------------|--------------------------------------------------------|
| `ESC` | Closes About, else the dashboard, else sends `{ ernest: 'leave' }` to the host | Closes About, else the dashboard, else restarts |
| `R` | Closes About and the dashboard, then restarts. Ignored with Cmd, Ctrl or Alt held, so browser reload still works | Does nothing |
| On-screen `ESC` key | Labeled `R`, restarts like the `R` key | Labeled `ESC`, same as the `ESC` key |

The report card's key hints match the mode. Where the on-screen keys show, it leaves out the `ESC` hint, because there is no such key to tap.

Any restart also cancels the pending 15-second auto-restarts (Y/N prompt and report card), with or without the flag, so a manual restart is never followed by a second one.

## Small windows

These apply with or without the flag. Iframes ignore the `width=1024` viewport tag, so embeds on a phone get the real, small size.

- **Chat** (`js/typing.js`): `scroll()` runs after text is appended and moves the text up by the measured overflow, leaving two lines of space below. The current question and its prompt stay visible.
- **Bar chart** (`js/barchart.js`): the SVG has a `viewBox` and fills its window's width, so bars and labels scale together.
- **Report card** (`style/style.css`): text size is capped by the window's height as well as its width, so wide, short windows show the whole card.

Checked embedded at 266x205, 347x264 and 728x560. At 266x205 everything fits, but the text is very small.

## Embedding

```html
<iframe src="https://ernest.seanmulholland.com/?monitor=false"
        allow="camera" title="ERNEST"></iframe>
```

- `allow="camera"` is required for a cross-origin iframe; without it the browser blocks the webcam.
- Use a 4:3 iframe. Wider shapes leave black sides and can clip popups.
- Focus the iframe on open, or keyboard input won't register until it is clicked.
- Remove the iframe on close rather than hiding it, so the webcam is released.
- The host page doesn't receive key presses while the iframe has focus. Instead, `ESC` with no popup open posts `{ ernest: 'leave' }` to the host. ERNEST doesn't stop or restart itself; the host should check `event.origin` and `event.source`, then remove the iframe:

```js
window.addEventListener('message', function(event) {
  if (event.origin !== 'https://ernest.seanmulholland.com') return;
  if (event.source !== iframe.contentWindow) return;
  if (event.data && event.data.ernest === 'leave') iframe.remove();
});
```

- There is no on-screen leave key, so touch hosts need their own close button.
