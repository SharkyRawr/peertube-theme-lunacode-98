# PeerTube Theme LunaCode 98

[![npm version](https://img.shields.io/npm/v/peertube-theme-lunacode-98)](https://www.npmjs.com/package/peertube-theme-lunacode-98)
[![npm downloads](https://img.shields.io/npm/dm/peertube-theme-lunacode-98)](https://www.npmjs.com/package/peertube-theme-lunacode-98)
![license](https://img.shields.io/github/license/SharkyRawr/peertube-theme-lunacode-98)
![PeerTube](https://img.shields.io/badge/PeerTube-%E2%89%A51.3.0-blue)

Retro Windows 98 look-and-feel for PeerTube using [`98.css`](https://github.com/jdan/98.css).

![PeerTube Theme LunaCode 98 screenshot](https://media.githubusercontent.com/media/SharkyRawr/peertube-theme-lunacode-98/main/.github/screenshot.jpg)

## Notes

- The stylesheet imports `98.css` from `https://unpkg.com/98.css`.
- If your PeerTube CSP blocks remote styles, vendor `98.css` into `assets/` and switch the `@import` to a local file.
- The client script only applies a `pt98-theme` body class; all visuals are CSS-driven for better layout stability.
