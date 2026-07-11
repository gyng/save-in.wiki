# Self-hosted Referer proxy

Chrome rejects `Referer` in the WebExtensions downloads API. Save In can
therefore send a matching download through a proxy operated and configured by
the user. Save In does not provide or recommend a public proxy service.

## Configure Save In

In **Advanced → Downloading**, enable the Referer option, configure its match
patterns, and enter a proxy template such as:

```text
https://downloads.example.net/fetch?url={url}&referer={referer}
```

`{url}` is required. `{referer}` is optional. Save In URL-encodes each value
before substitution and downloads the resulting HTTPS URL. Plain HTTP proxy
endpoints are accepted only on loopback addresses for local development. For example:

```text
https://downloads.example.net/fetch?url=https%3A%2F%2Fcdn.example%2Fimage.jpg&referer=https%3A%2F%2Fexample%2Fgallery
```

The proxy must decode the parameters, fetch `url` with the `Referer` request
header set to `referer`, and stream the response body back. Preserve useful
response headers such as `Content-Type` and `Content-Disposition`.

## Limitations

- The proxy receives the target URL, page URL, downloaded content, and the
  user's proxy-facing IP address.
- The proxy does not receive the user's target-site cookies. It generally works
  for public resources protected only by a Referer check, not downloads that
  require the user's logged-in session.
- A proxy failure, invalid configured template, or missing value required by a
  placeholder is reported as a failed download. Save In does not silently fetch
  the original URL without the requested Referer.
- Anyone who learns an unprotected endpoint could abuse it as an open proxy.
- Save In sends only HTTP(S) target URLs through the proxy. URL credentials and
  fragments are removed from the Referer before it is disclosed.
- Chrome records the proxy request URL in its downloads history. Do not put
  reusable administrative credentials or other long-lived secrets in the
  template. Prefer access controlled by the proxy's own session cookie, a
  private network, or a narrowly scoped and revocable credential.

## Security requirements

Do not deploy a generic unauthenticated URL fetcher. At minimum:

1. Require authentication or private-network access. Prefer a proxy session
   cookie over a reusable secret embedded in the template URL.
2. Allowlist the exact target hostnames the proxy may contact.
3. Accept only `https:` target and Referer URLs unless a local test explicitly
   requires HTTP.
4. Revalidate every redirect target against the allowlist.
5. Block loopback, private-network, link-local, and cloud-metadata addresses.
6. Apply response-size, redirect-count, and request-time limits.
7. Do not log full URLs when they can contain private tokens.

These controls prevent server-side request forgery (SSRF) and keep the endpoint
from becoming a public bandwidth relay.

## Minimal server contract

The implementation language and hosting provider do not matter. Its handler is
equivalent to:

```js
async function handle(request) {
  authenticate(request);

  const endpoint = new URL(request.url);
  const target = new URL(endpoint.searchParams.get("url"));
  const referer = new URL(endpoint.searchParams.get("referer"));

  assertAllowedTarget(target);
  assertAllowedReferer(referer);

  const response = await fetchFollowingValidatedRedirects(target, {
    headers: { Referer: referer.href },
  });

  return streamResponse(response, ["Content-Type", "Content-Disposition"]);
}
```

The named functions are deliberately not supplied as permissive placeholders:
authentication, DNS/IP checks, redirect validation, and streaming limits must
be implemented for the chosen runtime. A production deployment should use its
platform's maintained URL-fetching and SSRF-protection facilities.
