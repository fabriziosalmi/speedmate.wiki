# What gets cached

Read from `includes/Cache/CachePolicy.php` and `includes/Cache/CacheMetadata.php`, which are the authority when this disagrees with a summary elsewhere.

## The rules a request must pass

A page is cached only if **all** of these hold:

| Rule | Meaning |
| --- | --- |
| Not admin, **not logged in** | Logged-in visitors always get an uncached page |
| Method is `GET` | POST, HEAD and the rest are never cached |
| **No query string** | Unless the request is a cache-warming request |
| Not a feed, trackback, preview or search | These are dynamic by nature |
| URL not in the exclusion patterns | Your wildcard exclusions |
| No excluded cookie present | Your cookie exclusion list |
| Mode is not `disabled` | |

Note the third row: **any query string means no cache**. That is stricter than most caching plugins, and it is the single most common reason a page you expect to be cached is not.

## Three consequences worth planning for

### 1. Campaign and tracking links are never cached

`?utm_source=newsletter`, `?fbclid=...`, `?gclid=...`, and any other parameter a platform appends, all bypass the cache. So the visitors arriving from your newsletter, your ads and social media, exactly the traffic you most wanted to be fast, get an uncached page.

There is no setting that changes this. Strip the parameters at the edge if it matters: a reverse proxy or CDN rule that removes known tracking parameters before the request reaches WordPress restores cacheability, and analytics that read them client-side from the original URL still work.

### 2. Non-ASCII URLs are never cached

The cache path is built from the request URI and sanitised hard:

```php
if (preg_match('/[^a-zA-Z0-9\/\-_]/', $uri) && $uri !== '') {
    // rejected
}
```

Only letters, digits, `/`, `-` and `_` survive. Anything else means no cache path, and therefore no caching, with a warning in the log.

That includes:

- **Accented slugs**: `/città/`, `/perché-lo-facciamo/`, `/müller/`, `/año-nuevo/`
- **Percent-encoded URLs**, since `%` is not in the allowed set. Browsers encode non-ASCII paths, so this is the same case
- Slugs with any other punctuation

On a site whose permalinks come from natural-language titles in a language with accents, **this can silently exclude most of the site**. It is worth checking before concluding that SpeedMate is not helping: look for `invalid_characters_in_path` in the log.

The strictness is deliberate, and it is the right instinct: this path becomes a filesystem path, and a permissive sanitiser here is a directory-traversal bug. The trade-off is real all the same.

### 3. There is no mobile variant

The cache path is `CACHE_DIR/<host>/<uri>/index.html`. Host and path only: **no device, no login state, no language, no cookie.**

- **Responsive theme**: correct and efficient. One HTML document, CSS adapts it
- **Theme serving different markup per device**: whoever fills the cache first decides what everyone sees, until the entry expires
- **Currency, geo, A/B or language variation driven by a cookie**: same problem. Use the **cookie exclusion list** so those requests skip the cache entirely, rather than serving one visitor's variant to another

Logged-in users are not affected, because they are excluded from caching altogether rather than keyed separately.

## Dynamic content inside a cached page

For content that must be fresh on a cached page, the `[speedmate_dynamic]` shortcode marks a fragment that is rendered on every request while the rest of the page stays cached. WooCommerce cart and checkout use this path.

Use it for a greeting, a cart count, a session-specific notice. It is not a general escape hatch: every dynamic fragment is work done on each request, which is the cost the cache existed to avoid.

## Proving it

```bash
curl -sI https://example.com/ | grep -i x-speedmate-cache
```

`X-SpeedMate-Cache: HIT` means it was served from cache. No header, or a miss on every request, means one of the rules above rejected it. Work down the table: query string first, then login state, then the URL characters.
