Save in ships from **one Manifest V3 codebase** to both browsers. Most behaviour is identical; the differences below come from platform APIs, not separate builds. Chromium forks (Edge, Brave, Opera, Vivaldi) behave like Chrome.

For the manifest and background-model details, see **[[Manifest V3]]**.

## Feature differences

| Feature | Firefox | Chrome / Chromium |
| --- | --- | --- |
| Save whole tab strip (tab-strip context menu) | ✅ Yes | ❌ Not available (no `contexts: ["tab"]`) |
| Duplicate handling (Uniquify / Overwrite / Prompt) | ❌ Uses the browser's own conflict handling | ✅ Selectable per the **Conflict action** option |
| Last-used-path menu icon | ✅ Shown | ❌ Omitted (Chrome rejects menu `icons`) |
| Prompt on ambiguous filename | Browser-native | Extension routes via `onDeterminingFilename` |
| Referer for whitelisted sites | Blocking `webRequest` | `declarativeNetRequest` session rule |
| Large fetched downloads | `URL.createObjectURL` in the event page | Blob URL from an offscreen document, else a `data:` URL |

Everything else — paths, submenus, routing rules, renaming, variables, History, the external/config API — works the same on both.

## Why the internals differ

Same option, different engine underneath. Save in **feature-detects** the mechanism at runtime rather than sniffing the user agent, so the same code runs on both.

| Concern | Firefox (event page) | Chrome (service worker) |
| --- | --- | --- |
| Background model | Event page (`background.scripts`) — has a DOM | Service worker (`background.service_worker`) — no DOM, no `window` |
| Referer header | Blocking `webRequest` (still allowed in Firefox MV3) | `declarativeNetRequestWithHostAccess` session rule (blocking `webRequest` is gone) |
| Blob → download URL | `URL.createObjectURL` directly | `createObjectURL` inside an [offscreen document](https://developer.chrome.com/docs/extensions/reference/api/offscreen); `data:` URL fallback |
| `browser.*` promises | Promise-only (no callbacks) | Callback + promise; content scripts use callback `chrome.*` |
| Filename decision | `downloads.download` filename | `downloads.onDeterminingFilename` (`suggest()`) |

Both backgrounds are **non-persistent** — they sleep when idle and lose in-memory state on wake, so download-tracking state is persisted to session storage on both. See **[[Manifest V3]]** for the service-worker rules.

## Versions

- **Firefox 121+**
- **Chrome / Edge 121+** (and other Chromium browsers on an equivalent engine version)

If downloads stop working after a browser update, check the version first.
