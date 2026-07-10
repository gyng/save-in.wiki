Save in **4.0.0** is a Manifest V3 extension on both Firefox and Chrome, from a single `manifest.json`.

## Why Manifest V3


>Dear developer,
>
>We’re concluding the transition to Chrome Manifest V3 with the removal of all remaining Manifest V2 extensions from the Chrome Web Store on August 31, 2026.
>
>(…)
>
>– The Chrome Web Store Team

- **Chrome removed Manifest V2.** Chrome disabled MV2 extensions, so an MV3 build is required to stay on the Chrome Web Store. This was the forcing reason.
- **One manifest for both browsers.** Firefox supports MV3 too, so a single MV3 `manifest.json` now serves Firefox and Chrome instead of a per-browser setup — less divergence to maintain.
- **Lower idle cost.** The non-persistent background sleeps when unused. The trade-off is that in-memory state is lost on restart, so the download-tracking state is persisted to session storage (below).

## Requirements

- **Firefox 121+** — runs the background as an **event page** (`background.scripts`).
- **Chrome / Edge 121+** — runs the background as a **service worker** (`background.service_worker`).

Older browsers are not supported. If downloads stop working after an update, check your browser version first.

## What changed

- One MV3 manifest serves both browsers; each ignores the other's `background` key.
- The background is **non-persistent** on both — it sleeps when idle and wakes on events. In-flight downloads, the pending counter, and the recovery filename are persisted to session storage so a mid-download restart still fires notifications and keeps the routed name.
- Feature detection, not browser sniffing, picks each mechanism:

| Feature | Firefox (event page) | Chrome (service worker) |
| --- | --- | --- |
| Referer header | blocking `webRequest` | `declarativeNetRequest` session rule |
| Blob downloads | `URL.createObjectURL` (event pages have a DOM) | `createObjectURL` in an [offscreen document](https://developer.chrome.com/docs/extensions/reference/api/offscreen); base64 `data:` URL if unavailable |

See **[[Firefox vs Chrome]]** for the full per-browser breakdown.

## Deprecations and removals

WebExtension features removed or changed in Manifest V3, and how Save in adapts:

| Removed / changed | Replacement | In Save in |
| --- | --- | --- |
| Persistent background page | Non-persistent service worker (Chrome) / event page (Firefox) | Download-tracking state persisted to session storage |
| Blocking `webRequest` (Chrome only) | `declarativeNetRequest` | Referer header uses `declarativeNetRequestWithHostAccess` on Chrome, blocking `webRequest` on Firefox |
| `runtime.getBackgroundPage()` | Messaging (`runtime.sendMessage`) | The options page talks to the background over messages |
| `window` / `document` / `URL.createObjectURL` in the background (Chrome) | [offscreen document](https://developer.chrome.com/docs/extensions/reference/api/offscreen); data-URL fallback | Large fetched files get a blob URL from an offscreen document; base64 `data:` URL if it is unavailable |
| Cross-origin `fetch` from content scripts | Background `fetch` (host permission) | **Fetch via content script** deprecated → use **Fetch via Fetch API** |
| Remotely hosted code | Bundled only | N/A — all sources are first-party and unminified |

## User-visible notes

- Nothing to reconfigure — settings and menus carry over.
- The **Referer** feature uses different engine internals per browser but the same option and site whitelist.
- Downloads via the **Fetch API** fallback go through an [offscreen document](https://developer.chrome.com/docs/extensions/reference/api/offscreen) on Chrome — it has a DOM and `createObjectURL`, so large fetched files become a blob URL instead of being base64-buffered into a `data:` URL. If the offscreen document can't be created, it falls back to the `data:` URL path. Firefox event pages have `createObjectURL` directly, so no offscreen document is needed.

## Contributing

The MV3 rules (synchronous listener registration, no `window`/DOM in the worker, keeping the two background file lists in sync) are documented in [AGENTS.md](https://github.com/gyng/save-in/blob/master/AGENTS.md).
