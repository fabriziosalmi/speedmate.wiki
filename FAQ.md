# FAQ

### The cache header never says HIT

Are you logged in? Logged-in visitors are never served from cache, by design. Test in a private window or with `curl`. If it still misses, work down the rules in [What gets cached](What-Gets-Cached): a query string on the URL is the most common cause.

### Pages with a `?` in the URL are never cached

Correct, that is the policy: any query string bypasses the cache, except cache-warming requests. It affects campaign links, `utm_` parameters, `fbclid` and `gclid`. Strip them at a proxy or CDN if you need those visitors served from cache.

### My Italian, German or Spanish pages are not cached

Almost certainly the URL characters. The path sanitiser allows only letters, digits, `/`, `-` and `_`, so accented slugs and their percent-encoded forms are rejected and never cached. Look for `invalid_characters_in_path` in the log. See [What gets cached](What-Gets-Cached).

### Mobile visitors see the desktop layout

The cache has no mobile variant: one file per URL. With a responsive theme this is correct. With a theme that renders different HTML per device, the first cached version is served to everyone. In that case, exclude those pages or use a theme-level responsive approach.

### Currency, language or A/B variants leak between visitors

Same root cause: the cache path does not include your cookie. Add the cookie to the **cookie exclusion list** so those requests skip the cache entirely.

### A slider, a form or analytics stopped working

Beast Mode, in almost every case. Enable Preview Mode, find what is missing before you interact, and whitelist it. Full triage in [Beast Mode](Beast-Mode).

### My consent banner appears late

Whitelist the consent script immediately. Beyond the visual problem, a delayed banner means the page runs for a while with no banner and no consent recorded, and anything else that fires in that window is collecting data before consent.

### Does it work with WooCommerce?

Yes, with dynamic fragments for cart and checkout, and cached product pages. Cart and account pages should be in the exclusion list if you see anything stale; the checkout flow is the place to test first after enabling.

### Can I run it alongside another caching plugin?

No. Two full-page caches produce stale pages neither can explain. Object caching, Redis or Memcached, is a separate layer and is fine.

### How do I clear the cache from a deploy script?

```bash
wp speedmate flush && wp speedmate warm
```

Or `POST /wp-json/speedmate/v1/cache/flush`, keeping in mind the 60 requests per minute rate limit.

### What is the difference between Safe Mode and Beast Mode?

Safe Mode is caching, lazy loading with dimension injection, GZIP and LCP preloading: production-ready and unlikely to break anything. Beast Mode adds JavaScript deferral until first interaction, which is the biggest win and the biggest risk. Start with Safe Mode on a site you cannot test exhaustively.

### Is the cache flushed automatically?

Yes, on publishing, updating or deleting posts and pages, on plugin and theme activation, deactivation or update, and when settings change. Manual flush is for the cases those hooks do not cover, such as a change made directly in the database.
