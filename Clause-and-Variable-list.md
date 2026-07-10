## Clauses

Clauses are only used in rule definitions for routing and renaming to determine if a download should be renamed or routed.

### Output and Capture

|     |     |     |
| --- | --- | --- |
| `into:` | `:fileext:/foo` | [**Required**] Routes downloads to, or rewrites download filenames into the given pattern. End with a `/` to route into a folder **without** renaming — the file keeps its own name (e.g. `into: pdfs/`) |
| `capture:` | `pageurl` `pageurl,sourceurl` | [**Optional**] Selects the matcher for regex capture group variables ( `:$1:`, `:$2:`…). Split multiple capture targets with a `,`. |

### Matchers

Matcher clauses use [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) strings.

|     |     |     |
| --- | --- | --- |
| `context:` | `page` | Matches what is clicked { `media`, `link`, `selection`, `page`, `click`, `tab` (Firefox)} |
| `menuindex:` | `1` | Matches the menu index of the clicked menu item (1, 2, 3…) |
| `comment:` | `a menu item comment` | Matches the comment of the clicked menu item |
| `fileext:` | `jpg` | Matches the file extension |
| `filename:` | `actual_filename.jpg` | Matches the final filename |
| `frameurl:` | `http://www.google.com` | Matches the URL of the current frame |
| `linktext:` | `Click here to download` | [**Firefox**] Matches the link text or element `title` attribute |
| `mediatype:` | `image` | Matches the media type: `audio`, `video`, or `image` |
| `naivefilename:` | `cat.jpg` | Matches the naive filename |
| `pagedomain:` | `xyz.com` | Matches the page hostname |
| `pagetitle:` | `Welcome to my page!` | Matches the current page title |
| `pageurl:` | `http://www.google.com` | Matches the current page URL |
| `selectiontext:` | `"X-Cops" is the twelfth` | Matches the selection text |
| `sourcedomain:` | `cdn.xyz.com` | Matches the source hostname for media |
| `sourceurl:` | `http://cdn.xyz.com/pic.jpg` | Matches the source URL for media |

***

## Variables

Variables are used in directory and path patterns.

### Standard

Usable everywhere

|     |     |     |
| --- | --- | --- |
| `:date:` | 2000-01-01 | Current date |
| `:isodate:` | 20170123T123040Z | Current datetime as a UTC ISO8601 string |
| `:unixdate:` | 946684800 | Current datetime as a Unix timestamp |
| `:year:` | 2000 | Current year |
| `:month:` | 01  | Current month |
| `:day:` | 24  | Current day of month |
| `:hour:` | 13  | Current hour (24-hour) |
| `:minute:` | 46  | Current minute |
| `:second:` | 05  | Current second |
| `:weekday:` | friday | Day of week (English) |
| `:monthname:` | july | Month name (English) |
| `:ampm:` | pm | am or pm (local time) |
| `:isoweek:` | 28 | ISO-8601 week number (`:week:` also works) |
| `:pageurl:` | https://xyz.com/abc | URL of the page |
| `:pagedomain:` | xyz.com | Hostname of the page |
| `:pagerootdomain:` | xyz.com | Page hostname without subdomains |
| `:pagetitle:` | My Webpage Title! | Title of the page |
| `:pagetitleslug:` | my-webpage-title | Page title, lowercased and dashed |
| `:pagetitlesnake:` | my_webpage_title | Page title, lowercased with underscores |
| `:sourceurl:` | http://xyz.com/pic.jpg | URL of the source |
| `:sourcedomain:` | cdn.xyz.com | Hostname of the source |
| `:sourcerootdomain:` | xyz.com | Source hostname without subdomains |
| `:sourcepath:` | img_gallery_pic.jpg | Path of the source URL (separators sanitized) |
| `:tld:` | com | Last label of the source hostname |
| `:linktext:` | Direct link to image | [Firefox] Text of the link, or `title` attribute of element |
| `:selectiontext:` | A swan created using | The currently selected text on the page |
| `:naivefilename:` | file.jpg | The naive filename (URL-based). Use the routing feature if this fails. |
| `:naivefileext:` | jpg | The naive file extension (URL-based). Use the routing feature if this fails. |
| `:uuid:` | f47ac10b-…-0e02b2c3d479 | A random v4 UUID, unique per use |

### Routing and Filenames Only

Only usable when routing and rewriting filenames

|     |     |     |
| --- | --- | --- |
| `:filename:` | my\_image.jpg | Full actual filename (after Content-Disposition) |
| `:fileext:` | jpg | File extension, if available |
| `:counter:` | 1, 2, 3… | Advances once per saved download; persists across restarts. View/reset in More Options → Counter |
| `:mime:`, `:contenttype:` | image/jpeg | The server's Content-Type (via a HEAD request) |
| `:mimeext:` | jpg | File extension derived from the Content-Type (for extensionless URLs) |
| `:sha256:` | ba7816bf… | SHA-256 of the file's content, lowercase hex, for content-addressed / deduplicated names. **Fetches the file to hash it, then saves from that same fetch** (not downloaded twice); adds a small delay, skipped for very large files, blank if it can't be fetched |
| `:finalurl:`, `:redirecturl:` | https://cdn.…/file.jpg | The URL after following redirects (same HEAD as `:mime:`) |
| `:$1:`, `:$2:`… |     | Capture group where `1` = the n th capture group |

> Note: a literal `.` before a variable is trimmed from path segments, so put `:mimeext:` / `:fileext:` right after `:filename:` or use them as a directory (`by-type/:mimeext:/`).

### Decorative

Only usable in menu items

|     |     |
| --- | --- |
| `---` | Creates a separator in the context menu |