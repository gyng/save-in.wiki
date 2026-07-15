# Options and features

The options page is searchable: use the search box in the top bar to jump to a setting. Settings are stored locally and synchronized through the extension's settings pipeline where supported.

## Downloads menu

Define directories relative to the browser's default download directory. Use the visual editor for structured editing or switch to text mode for direct syntax.

- Drag rows vertically to reorder.
- Drop on the middle zone of a row to nest beneath it.
- Add `---` for a separator and `>name` for a submenu.
- Add `// comment` for rule metadata or `// (alias: Label)` for display text.
- Use **Always ask where to save** on one row when only that destination should
  open Save As. In text mode, this is stored as `// (dialog: true)` metadata.
- Use the live variable list to insert path variables.

WebExtensions cannot normally save outside the default download directory. A symlink inside that directory can point elsewhere, provided the target already exists.

## Save behavior

Save media, links, selections, pages, and supported tab-strip targets. Configure link preference, save-dialog conditions, duplicate handling, shortcut-file formats, notifications, context-menu access keys, and the click-to-save gesture.

Set **Recent locations** to show zero to five successfully used explicit
destinations in the context menu. Recent locations survive background restarts,
preserve destination-specific Save As behavior, and exclude private-window and
rule-selected destinations.

Under **Save as shortcuts**, **Save a source link beside downloaded media**
creates a shortcut next to media saved from the context menu or manually from
Page Sources. It uses the selected shortcut format and routed media name. The
sidecar bypasses routing, Save As, webhooks, and History so the media download
remains the primary operation.

Tab-strip context menus work in Firefox and Chrome 150+. Older supported Chrome versions omit them.

## Routing and renaming

Dynamic rules can rename files or route them based on page, source, filename, media, menu, and initiation context. Use the rule builder and template library for common cases, or edit text directly. The last-download panel shows current test data and live variables.

See [[Clause and Variable list]].

## Browser downloads

Ordinary browser-owned downloads can be recorded in Save In History. Chrome can also route matching downloads natively; Firefox offers an explicitly experimental cancel-and-replace path with important limitations.

See [[Browser downloads]].

## Page Sources

The Page Sources panel discovers page media, images, documents, and links. It
supports filtering, type facets, sorting, previews, URL copying, direct or batch
saving, automatic-rule drafts, and Save In context-menu actions.

See [[Page Sources]].

## History

History records saves locally with status, path, source, initiation context,
mechanism, menu/rule metadata, and useful variables. Filter, sort, select a date
range, choose columns, paginate, reveal completed files, copy saved paths or
source URLs, or export comprehensive JSON/CSV/TSV data.

See [[History]].

## Advanced and integrations

Advanced settings include an **Appearance → Theme** choice for following the operating system or forcing Save In's options, reference pages, and Page Sources to use dark or light colors. Advanced also includes filename sanitization, fallback fetching, scoped Referer rules, the persistent counter, backup/reset, and diagnostics. Optional [[Webhooks]] can notify a user-configured HTTPS workflow after a direct Save In download starts. External extensions can use the Download API only after their exact caller ID is entered under **Approved extensions** with **Allow**; approved IDs appear as removable rows, while an advanced line editor supports bulk changes. The empty default blocks all external downloads while leaving API discovery available. Rejected non-private callers appear under **Pending approval** with an **Approve** button, attempt count, request kind, and last-seen time. The rejected URL is never stored. The options page can also expose experimental WebMCP tools to compatible in-browser agents.

See [[Integrations]], [[Firefox vs Chrome]], [[Authenticated downloads and request context]], and [[Troubleshooting and diagnostics]].
