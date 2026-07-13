# Authenticated downloads and request context

Save In can use an existing browser session when it saves a resource, but it cannot replay every part of the page's original request. The result depends on how the download is acquired.

## Direct downloads

The normal path passes the resource URL to the browser's `downloads.download()` API. For HTTP and HTTPS URLs, the browser sends cookies that are applicable to the URL and the selected browser cookie store. Existing browser-managed authentication may also apply.

This is a new GET request. It does not copy a page's POST body, JavaScript-generated `Authorization` header, service-worker state, local/session storage, or other transient request data.

On Firefox, Save In can explicitly attach the current HTTP(S) page URL as the `Referer` when the Referer option is enabled and its filter matches. Chrome rejects this header for extension-owned downloads, so the option is unavailable there.

## Fetch then download

Fallback fetching, `:sha256:`, or the **Download through the extension (Fetch API)** option may make Save In fetch the resource first and then give the resulting Blob URL to the downloads API.

These extension-context fetches use `credentials: "include"`. This asks the browser to include applicable cookies and browser-managed credentials. Save In has host permission for the selected URL, which allows the extension context to make the cross-origin request.

The fetch is still extension-originated rather than a replay of the page request. Cookie SameSite and partitioning rules, third-party-cookie settings, private-browsing separation, and the selected cookie store can change which credentials are available. The original page's Referer is not attached to this fetch. Once the bytes have been fetched, the Blob download itself does not contact the original server again.

## Containers and private browsing

Save In does not currently pass Firefox's `cookieStoreId` to `downloads.download()`, so authentication that exists only inside a Firefox Container may not be available. The fetch path also does not reconstruct the originating tab's cookie partition or container context.

Private browsing uses a separate browser session when the extension is permitted to run there, but context should not be assumed to transfer between normal and private windows.

## What is not transferred

- POST bodies or form submissions
- Page-generated `Authorization` or other custom headers
- Page JavaScript, service-worker, local-storage, or session-storage state
- One-time request state that is not encoded in the URL or a browser cookie
- The page Referer on Chrome or on the fetch-to-Blob path
- A guaranteed Firefox Container or partitioned-cookie context

Signed or temporary URLs can still work when all required authorization is encoded in the URL and remains valid long enough for the new request.

## Troubleshooting authenticated resources

1. Check History's **mechanism** field to see whether the save used the downloads API directly or fetch plus downloads API.
2. Retry with **Download through the extension (Fetch API)** and fallback fetching disabled. Direct downloading most closely preserves the browser download manager's normal cookie behavior.
3. On Firefox, enable the Referer option and restrict its match filter to servers that require the page URL.
4. If the resource is available only inside a Firefox Container, test it in the default container as a diagnostic.
5. For segmented streams, page-generated authorization, or request bodies, use the Page Sources `yt-dlp` hand-off or a purpose-built downloader that can reconstruct the required request.

Do not include cookies, private signed URLs, or authentication headers in public issue reports. See [[Troubleshooting and diagnostics]] and [[Page Sources]].

## Browser documentation

- [Firefox `downloads.download()` cookies and cookie stores](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/downloads/download)
- [Chrome extension cross-origin requests and host permissions](https://developer.chrome.com/docs/extensions/develop/concepts/network-requests)
- [Fetch credentials](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#including_credentials)
