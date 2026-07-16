# Clause and variable reference

The options page contains a live, searchable reference generated from the installed extension. This page explains the same vocabulary for use outside the extension.

## Clauses

Separate rules with a blank line. Every rule needs at least one matcher and one `into:` line. Matcher values are JavaScript regular expressions; append flags to the clause name, for example `pageurl/i:`.

Rules are evaluated from top to bottom. Every matcher in a rule must match, and the first complete match wins. Save In applies that rule's `into:` destination and does not evaluate later rules against the original download or the first rule's output. Put more specific rules above broader fallback rules. The route debugger on the options page shows the selected rule and each clause's result before you apply changes.

### Output and capture

| Clause | Example | Meaning |
| --- | --- | --- |
| `into:` | `images/:pagedomain:/:filename:` | Required destination or rewritten filename. End with `/` to keep the resolved filename. |
| `capture:` | `pageurl,sourceurl` | Optional ordered list of matcher clauses that supply `:$1:`, `:$2:` and later capture variables. |

### Matchers

| Matcher | Matches |
| --- | --- |
| `context:` | How saving started, such as media, link, selection, page, click, tab, or browser download |
| `menuindex:` | Selected Save In menu position |
| `directory:` | Folder picked from the Save In menu. Matches by name, where `menuindex:` matches by position — inserting a folder renumbers every index. Empty for click to save and automatic saves, which pick no folder. |
| `comment:` | Comment attached to the selected menu item or external request |
| `pageurl:` / `pagedomain:` / `pagerootdomain:` | Page URL, hostname, or root domain |
| `pagetitle:` | Current tab title when available |
| `frameurl:` | Frame URL |
| `sourceurl:` / `sourcedomain:` / `sourcerootdomain:` | Source URL, hostname, or root domain |
| `referrerurl:` / `referrerdomain:` | Referrer URL or hostname; falls back to the page URL when no separate referrer is available |
| `linktext:` / `selectiontext:` | Visible link text or selected page text when supplied |
| `filename:` | Resolved filename, including Content-Disposition |
| `actualfileext:` | Extension of the resolved filename |
| `naivefilename:` | Early filename inferred from the source/page URL |
| `fileext:` | Historical source-URL extension matcher |
| `urlfileext:` | Extension derived from the best available source/final URL |
| `mediatype:` | `image`, `video`, or `audio` when known |
| `sourcekind:` | Page Sources category: `image`, `video`, `audio`, `stream`, `document`, or `link` |
| `mime:` / `contenttype:` | Normalized Content-Type, such as `application/pdf`; parameters are removed and matching may require a HEAD request |

Example:

```text
fileext/i: jpg|jpeg|png
into: images/:pagedomain:/:filename:
```

Automatic Page Sources rules use the same grammar. They must match the
synthetic `AUTO` context and include at least one page matcher and one source
matcher, for example:

```text
context: ^auto$
pagedomain: ^example\.com$
sourcekind: ^image$
into: automatic/:pagedomain:/
```

Use `context: auto` with page and source conditions to match automatic
downloads. The first eligible complete match sets the save location. Ordinary
rules without an explicit automatic context are not considered for unattended
Page Sources saves.

## Variables

Variables may be used in menu directories and output paths. Some values are unavailable for saves that did not originate from a page; unavailable values expand to an empty string.

### Date and generated values

| Variable | Meaning |
| --- | --- |
| `:date:` | Local date, `YYYY-MM-DD` |
| `:isodate:` | Compact UTC date and time |
| `:unixdate:` | Unix timestamp |
| `:year:` `:month:` `:day:` | Local date components |
| `:hour:` `:minute:` `:second:` | Local time components |
| `:weekday:` `:monthname:` `:ampm:` | Stable English date names/marker |
| `:isoweek:` / `:week:` | ISO-8601 week number |
| `:counter:` | Persistent counter, advanced once per saved download |
| `:uuid:` | Random UUID v4 |

### Page context

| Variable | Meaning |
| --- | --- |
| `:pageurl:` | Page URL |
| `:pagedomain:` | Page hostname |
| `:pagerootdomain:` | Page root domain; common multi-label suffixes such as `co.uk` are preserved |
| `:pagetitle:` | Page title |
| `:pagetitleslug:` | Lowercase title separated with hyphens |
| `:pagetitlesnake:` | Lowercase title separated with underscores |
| `:linktext:` | Link text or element title when available |
| `:selectiontext:` | Selected text when available |

### Source URL

| Variable | Meaning |
| --- | --- |
| `:sourceurl:` | Source URL |
| `:sourcedomain:` | Source hostname |
| `:sourcerootdomain:` | Source root domain; common multi-label suffixes such as `co.uk` are preserved |
| `:sourcepath:` | Source URL path with the leading slash removed |
| `:tld:` | Last source-hostname label |
| `:naivefilename:` | Filename inferred from the URL |
| `:naivefileext:` / `:urlfileext:` | Extension inferred from the URL |

### Resolved file and network values

| Variable | Meaning |
| --- | --- |
| `:filename:` | Resolved filename |
| `:fileext:` / `:actualfileext:` | Extension of the resolved filename |
| `:mime:` / `:contenttype:` | Content-Type discovered by a shared HEAD request |
| `:mimeext:` | Extension inferred from Content-Type |
| `:finalurl:` / `:redirecturl:` | URL after redirects from that HEAD request |
| `:sha256:` | Lowercase content hash; requires fetching the bytes and may be blank on failure or limits |
| `:$1:` `:$2:` … | Regex capture values selected by `capture:` |

Network-derived variables may add latency and can be blank when a server rejects HEAD/fetch requests.

`mime:` and `contenttype:` are matcher clauses, while `:mime:` and `:contenttype:` are output variables. Likewise, `pagerootdomain:` and `sourcerootdomain:` match a root domain, while their colon-wrapped forms insert one into a destination.

## Menu instructions

| Line | Meaning |
| --- | --- |
| `---` | Separator |
| `>submenu` | Submenu heading; add one `>` per nesting level |
| `images // comment` | Comment used by `comment:` rules |
| `images // (alias: Pictures)` | Display alias while retaining the real directory |
| `images // (dialog: true)` | Always open Save As for this destination |
