How other extensions, scripts, and AI agents drive Save in. It listens on `browser.runtime.onMessageExternal` (any extension) and `onMessage` (same extension), and — experimentally — registers [WebMCP](https://developer.chrome.com/docs/ai/webmcp) tools.

Extension IDs are platform-specific:

- Chrome Web Store: `jpblofcpgfjikaapfedldfeilmpgkedf`
- Firefox: `{72d92df5-2aa0-4b06-b807-aa21767545cd}`

The options page shows the ID of the installed build. Other extensions must send to the ID for the browser they are running in.

User-configurable recipes are collected on this page. If you maintain another extension, use the separate [extension integration guide](Extension-integration-guide).

---

## Download API (v1)

Push a URL into the routing/rename pipeline. `PING` first to negotiate the version.

```js
// Choose the ID for the browser running the calling extension.
const ID = "jpblofcpgfjikaapfedldfeilmpgkedf"; // Chrome
// const ID = "{72d92df5-2aa0-4b06-b807-aa21767545cd}"; // Firefox

// Discover the version and capabilities
await browser.runtime.sendMessage(ID, { type: "PING" });
// -> { type: "PONG", body: { version: 1, capabilities: [...] } }

// Save a URL
await browser.runtime.sendMessage(ID, {
  type: "DOWNLOAD",
  body: {
    url: "https://example.com/pic.jpg",
    comment: "foo", // optional; matched by `comment:` rules
    info: {
      // all optional
      pageUrl: "https://example.com/",
      srcUrl: "https://example.com/pic.jpg",
      selectionText: "…",
    },
  },
});
// -> { status: "OK", version, url }
//  | { status: "ERROR", error, message, version }
```

- `error` is `BAD_REQUEST`, `INVALID_URL`, or `UNKNOWN_TYPE`.
- Only `http(s)`, `ftp`, `data`, and `blob` URLs are accepted.
- The download runs through the same routing rules, `:variables:`, Referer feature, auto-retry, history, and notifications as a context-menu save. `status: "OK"` means accepted, not finished.

Callers that cannot construct a dynamic URL can explicitly target the active tab. Check that `PING` advertises `active_tab`, then send:

```js
await browser.runtime.sendMessage(ID, {
  type: "DOWNLOAD",
  body: {
    version: 1,
    target: "activeTab",
    comment: "my-extension",
  },
});
```

Save In prefers the originating tab when the message came from a tab. Messages sent by another extension's background context use the active tab in the last-focused browser window. An explicit `url` takes precedence when both `url` and `target` are present.

---

## Foxy Gestures

**Firefox only.**

![](https://user-images.githubusercontent.com/370496/58122209-ac787180-7c3b-11e9-8d52-2c6f0ca231a3.gif)

1. Foxy Gestures → options → `User Scripts` → new gesture.
2. Use this script (the ID is Save in's Mozilla Addons ID):

   ```js
   const source = data.element.mediaInfo && data.element.mediaInfo.source;

   if (source) {
     browser.runtime.sendMessage("{72d92df5-2aa0-4b06-b807-aa21767545cd}", {
       type: "DOWNLOAD",
       body: {
         url: source,
         info: { pageUrl: `${window.location}`, srcUrl: source },
         comment: "foo",
       },
     });
   }
   ```

3. Assign a gesture to the script.

`comment` is targetable in routing rules:

```
comment: foo
into: ./from-foxy/:filename:
```

---

## Gesturefy

**Firefox only.** Gesturefy has a built-in cross-add-on command, so no user script is required.

1. Open Gesturefy's settings and create or edit a gesture.
2. Select **Send message to other add-on** as its command.
3. Set **Add-on ID** to `{72d92df5-2aa0-4b06-b807-aa21767545cd}`.
4. Set **Message** to:

   ```json
   { "type": "DOWNLOAD", "body": { "version": 1, "target": "activeTab", "comment": "gesturefy" } }
   ```

5. Turn **Parse message** on, save the gesture, and try it on an ordinary web page.

Route these saves independently with:

```
comment: gesturefy
into: ./from-gesturefy/:filename:
```

The command cannot run on Firefox-restricted pages such as `about:` pages or Mozilla's add-on site.

---

## Tridactyl

**Firefox only.** Tridactyl can bind an Ex command that messages Save In from its background context. Run these two commands in Tridactyl's command line:

```
:command savein jsb browser.runtime.sendMessage("{72d92df5-2aa0-4b06-b807-aa21767545cd}", {type: "DOWNLOAD", body: {version: 1, target: "activeTab", comment: "tridactyl"}})
:bind ,s savein
```

Press `,s` to route and save the active page. Choose another key sequence if that binding is already in use. For persistent dotfile configuration, put the same commands without their leading `:` characters in `tridactylrc`.

Route these saves independently with:

```
comment: tridactyl
into: ./from-tridactyl/:filename:
```

Like other WebExtensions, Tridactyl cannot invoke this binding from browser-restricted pages.

---

## Config API

Read the schema, validate paths/rules, and apply config — the basis for scripted and AI-assisted setup.

- `GET_SCHEMA` → `{ version, options: [{ name, type, default, description }] }`. Read-only.
- `VALIDATE` `{ paths?, filenamePatterns? }` → `{ pathErrors, ruleErrors, menuPreview }`. Dry-run, read-only.
- `GET_KEYWORDS` → `{ variables, matchers }` — the `:variables:` (paths/filenames) and clause matchers (`fileext`, `into`, `capture`, … for Dynamic Downloads rules).
- `APPLY_CONFIG` `{ config: { name: value } }` → `{ applied, rejected }`. Validated against the schema (unknown keys and type mismatches rejected). **Same-extension only** — not reachable via `onMessageExternal`.

---

## AI agents (WebMCP, experimental)

In a [WebMCP](https://developer.chrome.com/docs/ai/webmcp)-capable Chrome, the options page registers five tools an in-browser agent can call.

| Tool                      | Purpose                                                    | Input                                  |
| ------------------------- | ---------------------------------------------------------- | -------------------------------------- |
| `save_in_get_schema`      | List every option with its type, default, and description  | `{}`                                   |
| `save_in_list_vocabulary` | List `:variables:` and Dynamic Downloads matchers          | `{}`                                   |
| `save_in_validate_config` | Dry-run paths/rules and optionally trace a sample download | `{ paths?, filenamePatterns?, info? }` |
| `save_in_apply_config`    | Validate and store a partial configuration                 | `{ config: { optionName: value } }`    |
| `save_in_download`        | Save a URL through the normal routing/rename pipeline      | `{ url, pageUrl?, comment? }`          |

### Connect

1. In Chrome, enable `chrome://flags/#enable-webmcp-testing` and relaunch. Origin-trial builds can use their trial enrollment instead.
2. Open Save In's options page and keep the tab open.
3. Under Advanced → External integrations → WebMCP, confirm `Active — 5 tools registered`.
4. Point your in-browser agent at the tab.

Ask in plain language — e.g. _"sort my downloads into folders by website and date, number each file, and notify me only on failures."_ The recommended flow is:

1. `save_in_get_schema`
2. `save_in_list_vocabulary`
3. `save_in_validate_config`
4. Fix any `pathErrors` or `ruleErrors`
5. `save_in_apply_config`

Example validation input for a positive `fileext` trace:

```json
{
  "filenamePatterns": "fileext: jpg\ninto: gallery/:sourcedomain:/:filename:",
  "info": {
    "srcUrl": "https://example.test/photo.jpg",
    "filename": "photo.jpg",
    "pageUrl": "https://example.test/gallery"
  }
}
```

Use `srcUrl` for `fileext` matching. If the sample only has `url`, use the `urlfileext` matcher. A successful trace reports the selected rule and the expanded, sanitized final path.

`save_in_apply_config` is partial: omitted options stay unchanged; omission does not delete a stored key. To restore an option, apply the default returned by `save_in_get_schema`. Unknown options, malformed tool arguments, and type mismatches are rejected.

For manual debugging, `document.modelContext.executeTool(tool, args)` expects `args` as a JSON string. Chrome may also return structured results as JSON text, so debugging clients should decode either form. Normal agents handle this transport detail themselves.

The tools are annotated so agents can distinguish read-only operations from config/download mutations and inputs that may contain untrusted page data. The API is still subject to change and the tools remain available only while the options tab is open.

---

## Trust model

- `onMessageExternal` accepts from **any** installed extension and triggers downloads. The URL scheme is validated but senders aren't allowlisted — treat "can install an extension" as the trust boundary.
- `APPLY_CONFIG` is deliberately internal-only.
- No `externally_connectable` block, so **web pages** can't message Save in directly — only extensions can.
