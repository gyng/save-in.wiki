Save in **4.0.0** is a Manifest V3 extension on both Firefox and Chrome, from a single `manifest.json`.

## Why Manifest V3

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
| Blob downloads | `URL.createObjectURL` | base64 `data:` URL fallback |

## Deprecations and removals

WebExtension features removed or changed in Manifest V3, and how Save in adapts:

| Removed / changed | Replacement | In Save in |
| --- | --- | --- |
| Persistent background page | Non-persistent service worker (Chrome) / event page (Firefox) | Download-tracking state persisted to session storage |
| Blocking `webRequest` (Chrome only) | `declarativeNetRequest` | Referer header uses `declarativeNetRequestWithHostAccess` on Chrome, blocking `webRequest` on Firefox |
| `runtime.getBackgroundPage()` | Messaging (`runtime.sendMessage`) | The options page talks to the background over messages |
| `window` / `document` / `URL.createObjectURL` in the background (Chrome) | data-URL fallback; [offscreen document](https://developer.chrome.com/docs/extensions/reference/api/offscreen) | Blob downloads use the data-URL fallback (offscreen planned) |
| Cross-origin `fetch` from content scripts | Background `fetch` (host permission) | **Fetch via content script** deprecated → use **Fetch via Fetch API** |
| Remotely hosted code | Bundled only | N/A — all sources are first-party and unminified |

## User-visible notes

- Nothing to reconfigure — settings and menus carry over.
- The **Referer** feature uses different engine internals per browser but the same option and site whitelist.
- Very large downloads via the **Fetch API** fallback are currently held in memory on Chrome (a service worker has no `createObjectURL`, so the blob is base64-encoded into a `data:` URL); prefer it only for sites that need it. A planned fix uses Chrome's [Offscreen Documents](https://developer.chrome.com/docs/extensions/reference/api/offscreen) API — an offscreen page has a DOM and `createObjectURL`, so large fetched files can be turned into a blob URL and saved without base64 buffering.

## Contributing

The MV3 rules (synchronous listener registration, no `window`/DOM in the worker, keeping the two background file lists in sync) are documented in [AGENTS.md](https://github.com/gyng/save-in/blob/master/AGENTS.md).
