<div align="center">

# Tab & User Activity Monitor

**A live log of what any website can see while you browse it.**

Tab switches, window focus, idle time, clipboard copies, text selection and keystrokes, printed to a terminal as they happen.<br>
A small React demo built on standard browser events. No extensions, no tracking scripts, nothing sent anywhere.

[**Open the demo →**](https://tab-user-activity-monitor.vercel.app/) &nbsp;·&nbsp; [What it detects](#what-it-detects) &nbsp;·&nbsp; [How it works](#how-it-works) &nbsp;·&nbsp; [Run locally](#run-locally)

[![Live demo](https://img.shields.io/badge/demo-live-2ea44f?style=flat-square)](https://tab-user-activity-monitor.vercel.app/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
![React](https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-f7df1e?style=flat-square&logo=javascript&logoColor=black)
[![Stars](https://img.shields.io/github/stars/neomorrison/Tab-User-Activity-Monitor?style=flat-square)](https://github.com/neomorrison/Tab-User-Activity-Monitor/stargazers)

<br>

<a href="https://tab-user-activity-monitor.vercel.app/"><img src="docs/screenshot.jpg" alt="Terminal log of highlighted text, copied text, key presses and focus changes" width="100%"></a>

</div>

## Why

Online exams, proctoring tools and "anti-cheat" quiz sites all claim to know when you leave the tab. Most people assume that takes something invasive. It doesn't: a few standard DOM events are enough, and any page can listen to them. This demo makes that visible. Open it, switch tabs, copy some text, go idle, and watch the log.

Useful for explaining browser privacy to students, testing what an exam page can actually detect, and as a starting point for focus or attention tracking in your own app.

## What it detects

| Event | Logged as | Source |
| --- | --- | --- |
| Tab switch or minimize | `Document hidden (tab switch or minimized)` | `visibilitychange` |
| Back on the tab | `Document visible` | `visibilitychange` |
| Window loses or gains focus | `Window lost focus` / `Window gained focus` | `blur` / `focus` |
| No input for 60 seconds | `User is idle (no interaction for 60s)` | timer reset by mouse, keys, scroll and clicks |
| Leaving the page | `User is attempting to leave the page` | `beforeunload` |
| Copy | `User copied: "..."` with the clipboard text | `copy` + Clipboard API |
| Text selection | `User highlighted text: "..."` | `mouseup` + `getSelection()` |
| Key presses while the tab is active | `Key pressed: c` | `keydown` |

Alerts (leaving, idle, blocked clipboard reads) print in red. The page background turns red while the tab is inactive and green when you're back.

## How it works

The whole app is one component, `src/App.js`.

**Event listeners.** A `useEffect` registers listeners on `document` and `window` for the events above and removes them on cleanup. Each handler appends a timestamped entry to a `logs` array in state, with an `isAlert` flag that picks the color.

**Idle detection.** Mouse movement, key presses, scrolling and clicks all reset a 60-second timeout. When it fires, the app logs an idle alert; the next interaction logs "User is active again".

**Clipboard.** On `copy`, the handler calls `navigator.clipboard.readText()`. Browsers that block or prompt for clipboard reads cause a "clipboard read denied" alert instead, which is itself a useful lesson in what the Clipboard API allows.

**Terminal view.** Entries render in a dark, monospace panel that auto-scrolls to the newest line. The body class switches between `active` and `inactive` to animate the background color.

Nothing is sent anywhere. The log lives in memory and disappears when you close the tab.

## Run locally

Requirements: Node.js 16+.

```bash
git clone https://github.com/neomorrison/Tab-User-Activity-Monitor.git
cd Tab-User-Activity-Monitor
npm install
npm start          # http://localhost:3000
```

```bash
npm run build      # static site in build/
```

## Project structure

```
public/index.html   page shell and meta tags
src/App.js          listeners, idle timer, log state and terminal UI
src/App.css         terminal styling and active/inactive backgrounds
src/index.js        React entry point
```

## Contributing

Ideas and pull requests are welcome. Good first additions: paste and right-click detection, mouse leaving the window, devtools-open heuristics, page lifecycle `freeze` and `resume` events, a fullscreen exit detector, and an export button for the log.

If this demo helped you explain browser tracking to someone, a ⭐ helps other people find it.

## Disclaimer

This is an educational demo. It shows signals that browsers expose to every page; it does not bypass any browser protection. If you add activity tracking to your own site, tell your users what you collect and why.

## License

[MIT](LICENSE)
