# Authenticated downloads and request context

Save In can use an existing browser session when it saves a resource, but it cannot replay every part of the page's original request. The result depends on how the download is acquired.

## Direct downloads

The normal path passes the resource URL to the browser's `downloads.download()` API. For HTTP and HTTPS URLs, the browser sends cookies that are applicable to the URL and the selected browser cookie store. Existing browser-managed authentication may also apply.

This is a new GET request. It does not copy a page's POST body, JavaScript-generated `Authorization` header, service-worker state, local/session storage, or other transient request data.

On Firefox, Save In can explicitly attach the current HTTP(S) page URL as the `Referer` when the Referer option is enabled and its filter matches. Chrome rejects this header for extension-owned downloads, so the option is unavailable there.

## Fetch then download

Fallback fetching, `:sha256:`, or the **Download through the extension (Fetch API)** option may make Save In fetch the resource first and then give the resulting Blob URL to the downloads API.

By default, new installations make these extension-context requests with `credentials: "omit"`. Enable **Use website sign-in cookies for extension requests** to use `credentials: "include"` for Fetch and metadata requests. This asks the browser to include applicable cookies and browser-managed credentials. Save In never reads, stores, or exposes the raw cookie values. Existing configured profiles retain their previous credential-including behavior until the option is changed.

The fetch is still extension-originated rather than a replay of the page request. Cookie SameSite and partitioning rules, third-party-cookie settings, private-browsing separation, and the selected cookie store can change which credentials are available. The original page's Referer is not attached to this fetch. Once the bytes have been fetched, the Blob download itself does not contact the original server again.

## Firefox Containers and private browsing

Direct Firefox downloads automatically keep the originating tab's private-browsing context. To preserve a Firefox Container for direct HTTP(S) downloads, enable **Preserve Firefox Container authentication for direct downloads** in Options. Firefox then asks for its optional `cookies` permission. Save In uses that permission only to pass the tab's opaque `cookieStoreId` to `downloads.download()`; it does not call the cookies API to read cookie values. Disabling the option removes the optional permission.

The Container option does not apply to Fetch-to-Blob downloads: extension Fetch cannot select the originating Firefox Container. A fetched Blob from a private tab remains associated with Firefox's private download manager, but the preceding extension Fetch cannot reconstruct the tab's private cookie store. Prefer a direct download when Container or private-session authentication matters.

## What is not transferred

- POST bodies or form submissions
- Page-generated `Authorization` or other custom headers
- Page JavaScript, service-worker, local-storage, or session-storage state
- One-time request state that is not encoded in the URL or a browser cookie
- The page Referer on Chrome or on the fetch-to-Blob path
- A Firefox Container or private-cookie context on the Fetch-to-Blob path

Signed or temporary URLs can still work when all required authorization is encoded in the URL and remains valid long enough for the new request.

## Troubleshooting authenticated resources

1. Check History's **mechanism** field to see whether the save used the downloads API directly or fetch plus downloads API.
2. Prefer a direct download when Firefox Container or private-session authentication matters.
3. If the extension must fetch the bytes first, enable **Use website sign-in cookies for extension requests** and retry. SameSite, partitioning, and third-party-cookie rules can still prevent a cookie from being sent.
4. On Firefox, enable the Referer option and restrict its match filter to servers that require the page URL.
5. If a direct resource is available only inside a Firefox Container, grant **Preserve Firefox Container authentication for direct downloads** and retry from that Container tab.

Do not include cookies, private signed URLs, or authentication headers in public issue reports. See [[Troubleshooting and diagnostics]] and [[Page Sources]].

## Browser documentation

- [Firefox `downloads.download()` cookies and cookie stores](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/downloads/download)
- [Chrome extension cross-origin requests and host permissions](https://developer.chrome.com/docs/extensions/develop/concepts/network-requests)
- [Fetch credentials](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#including_credentials)
