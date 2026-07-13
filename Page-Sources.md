# Page Sources

Page Sources is an optional in-page panel for inspecting and saving resources discovered on the current page.

## Open and position the panel

Use the toolbar action, the Page Sources context-menu toggle, or the configurable browser command. The suggested shortcut is `Ctrl+Shift+G` (`Command+Shift+G` on macOS). The panel's open state persists across tabs.

Cycle the alignment control to place the panel on the right, bottom, left, or top. Resize it by dragging its edge. Opening and closing use a short transition, and the panel uses an isolated high stacking layer to avoid most page content.

## Choose a panel theme

Open **Advanced → Appearance → Theme** to choose how Save In is colored:

- **System** follows the operating-system light or dark preference.
- **Dark** always uses the panel's dark palette.
- **Light** always uses the panel's light palette.

The override applies to the Save In options and reference pages as well as Page Sources. It does not change the current website. An open panel and the options page update immediately when the setting changes.

## What it finds

Depending on options, the panel includes:

- Images and image links
- Audio and video URLs
- Documents such as PDFs
- Ordinary links
- CSS background images
- Resource hints and dynamically detected sources

Some media players expose only a `blob:` URL, encrypted media, or a manifest assembled by page scripts. Save In cannot always recover a standalone file URL. HLS/DASH manifests may be shown as media-like sources; where appropriate, entries can provide a copyable `yt-dlp` command rather than pretending the manifest is the final video file.

## Working with results

- Filter by URL, name, or visible metadata.
- Use type facets and their counts to narrow results.
- Sort by available size, detection time, or other displayed fields.
- Hover images/media for a larger HTML preview; media previews autoplay muted.
- Hover a located resource to outline its page element when one can be identified.
- Alt-click an entry for direct saving.
- Right-click an entry to use the normal Save In destination menu.
- Copy one URL or all URLs in the current filtered result set.

File size is best-effort. Many servers omit `Content-Length`, reject HEAD requests, use compression/ranges, or generate content dynamically.

## Privacy and performance

Discovery runs locally in the tab and extension. Live scanning can observe newly added page elements and network-visible resources, but Save In does not request `webRequest`. Disable source categories or live discovery in options if a page is unusually large or dynamic.
