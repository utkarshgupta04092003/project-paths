# Browser Extensions

Build small add-ons that change how a browser works for one person: badges, highlighters, a new tab page, tools for tabs, forms and notes, a focus blocker, a side panel and a release kit. These projects suit students who know basic web pages. Afterwards you can build an extension that asks for little, keeps its data in the browser and survives being reloaded.

## Before you start

Know basic HTML, CSS and JavaScript: elements, events, functions, arrays and objects. Be able to read the browser's console (the panel that shows messages and errors). Learn promises (`async` and `await`) early, as most extension functions use them. In this category the browser decides the language: extensions run JavaScript with HTML and CSS. A tool that compiles to JavaScript is also fine.

You need a text editor, a Chromium browser (such as Chrome or Edge) or Firefox, and any small web server that serves a folder. Everything is free and runs offline.

Use Manifest V3, the current format of `manifest.json` (the settings file of an extension). Ask only for the permissions a guide lists.

**Load it in a Chromium browser**

1. Open `chrome://extensions` (Edge: `edge://extensions`).
2. Turn on Developer mode.
3. Press Load unpacked and choose the folder that holds `manifest.json`.

**Load it in Firefox**

1. Open `about:debugging` and choose This Firefox.
2. Press Load Temporary Add-on and choose `manifest.json`.

Firefox removes a temporary add-on and its saved data when it closes, so load it again. When a guide says to restart the browser, use the Reload button in `about:debugging` instead; data stays if your add-on has an ID (see below). If a script does not run on a page, open `about:addons` and check the extension's permissions.

After a code change, press Reload on the extension's card, then reload the test page. Where a guide says "reload the extension", use that button. Errors appear on the card or in the inspector opened from it.

**Open a test page**

Save the guide's HTML in a folder that is separate from your extension. Serve that folder, for example with `python -m http.server 8000 --bind 127.0.0.1`, and visit `http://localhost:8000/page.html`. Use your own file name. In `manifest.json`, write match patterns (the addresses an extension may work on) without a port, such as `http://localhost/*`, because Firefox does not accept ports there.

**Differences to plan for**

- The background script (code with no page of its own) can be stopped at any time. Save what matters with the `storage` API, not in variables.
- Chromium runs it as a service worker, Firefox as a script. To support both, give `background` both `"service_worker": "background.js"` and `"scripts": ["background.js"]`. Chromium may then list a warning about `background.scripts`; ignore it.
- For Firefox, also set an ID under `browser_specific_settings.gecko.id`, such as `notes@example.test`.
- Page text is untrusted. Insert it as text, never as HTML.

## Projects

| Project | What you'll practice | Time |
| :--- | :--- | ---: |
| [01. Reading Time Badge](01-reading-time-badge/) | Content scripts, counting visible text | 5–8 hours |
| [02. Word Highlighter](02-word-highlighter/) | Changing a page safely, undoing it | 8–12 hours |
| [03. My New Tab Page](03-my-new-tab-page/) | Replacing the new tab, saved settings | 8–12 hours |
| [04. Clean Link Copier](04-clean-link-copier/) | Context menus, URL parts, clipboard | 7–10 hours |
| [05. Page Comfort Reader](05-page-comfort-reader/) | Injected styles, per-site settings | 8–12 hours |
| [06. Tab Finder and Tidier](06-tab-finder-and-tidier/) | Tabs, search, duplicate closing with undo | 12–16 hours |
| [07. Page Notes](07-page-notes/) | Saving notes per address | 10–14 hours |
| [08. Text Snippet Expander](08-text-snippet-expander/) | Typing shortcuts, cursor position, editable fields | 12–16 hours |
| [09. Table to CSV Exporter](09-table-to-csv-exporter/) | Reading tables, merged cells, downloads | 12–16 hours |
| [10. Read Later List](10-read-later-list/) | Popup, saved state, badge count | 10–14 hours |
| [11. Form Draft Keeper](11-form-draft-keeper/) | Saving drafts, skipping private fields | 14–18 hours |
| [12. Offline Glossary Popup](12-offline-glossary-popup/) | Selected text, isolated styles | 8–10 hours |
| [13. Page to Markdown Clipper](13-page-to-markdown-clipper/) | Walking a page, conversion rules | 10–14 hours |
| [14. Site Time Report](14-site-time-report/) | Active tab time, idle, a background script that stops | 12–16 hours |
| [15. Focus Session Blocker](15-focus-session-blocker/) | Blocking rules, schedules, temporary unlock | 14–18 hours |
| [16. Accessibility Spot Checker](16-accessibility-spot-checker/) | Missing labels, heading order, contrast | 10–14 hours |
| [17. Keyboard Command Palette](17-keyboard-command-palette/) | Shortcuts, messages between parts | 12–16 hours |
| [18. Window Session Saver](18-window-session-saver/) | Saving and restoring windows, failed tabs | 12–16 hours |
| [19. Local Price Watcher](19-local-price-watcher/) | Alarms, notifications, reading changed values | 12–16 hours |
| [20. Side Panel Research Board](20-side-panel-research-board/) | Side panel, live updates between tabs | 14–18 hours |
| [21. Extension Upgrade and Release Kit](21-extension-upgrade-and-release-kit/) | Stored data upgrades, permissions, packaging for two browsers | 14–18 hours |

## Suggested order

Start with 01, then 02 and 03. They teach content scripts (code that runs inside a page), safe page changes and saved settings. If short of time, choose 01, 06 and 11.

After 01–03, follow any of these paths:

- Reading and changing pages: 04, 05, 08, 12, 13, 16.
- Saving and exporting: 07, 09, 10, 11.
- Tabs, windows and time: 06, 14, 15, 18, 19.
- Parts that talk to each other: 17, 20.

Do 21 last. It upgrades and packages an extension you already understand.

[See all categories](../README.md)
