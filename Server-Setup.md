# Server setup

## Requirements

- WordPress 6.0 or newer, 6.4 or newer recommended
- PHP 7.4 or newer, 8.1 or newer recommended
- Apache with `mod_rewrite`, or Nginx
- Write access to `wp-content/`, and to `.htaccess` on Apache

## Apache

The plugin generates its `.htaccess` rules automatically, which is why `.htaccess` needs to be writable. If it is not, caching still stores files but the server will not serve them directly, so you lose most of the benefit while everything appears to work.

Check after activation that the SpeedMate block is present in `.htaccess`, and that `AllowOverride` in the vhost permits it. `AllowOverride None` silently ignores the file.

## Nginx

Nginx does not read `.htaccess`, so the configuration is manual: the plugin provides the rules and you add them to your server block, then reload.

Until you do, PHP still serves cached HTML through WordPress, which is faster than a full render and slower than a static file. Two different levels of "it works": verify which one you are on with the timings, not just the cache header.

## Permissions

```bash
wp-content/cache/speedmate/   # created by the plugin, must be writable
.htaccess                     # Apache only, must be writable
```

Everything else is normal WordPress. If cache files are not appearing, permissions are the first thing to check, and the PHP error log will usually say so.

## Multisite

Each site gets its own cache directory, with network-level settings as a fallback. The cache path starts with the host, so sites do not collide.

Two practical notes: a network-wide flush means flushing per site unless you use WP-CLI across the network, and a site with a language-specific domain still needs the URL character constraints from [What gets cached](What-Gets-Cached).

## Verifying it works

```bash
# The cache header
curl -sI https://example.com/ | grep -i x-speedmate-cache

# Stats
wp speedmate stats

# Force a rebuild and watch it fill
wp speedmate flush
wp speedmate warm
```

`X-SpeedMate-Cache: HIT` on the second request to a page is the confirmation you want. On the first request, a miss is correct.

Do the check **logged out**, in a private window or with curl. Logged in, you are never served from cache and the header will never say HIT, which sends people looking for a problem that is not there.

## Other management routes

| Route | Use |
| --- | --- |
| Admin bar | Flush from any page while browsing |
| Settings page | Clear all cache |
| `wp speedmate flush\|warm\|stats\|gc\|info` | Scripting and cron |
| `POST /wp-json/speedmate/v1/cache/flush` | Deploy hooks and CI |

The REST endpoints are rate limited, 60 requests per minute by default, with idempotency keys on state-changing operations. Worth knowing before you wire a deploy pipeline that flushes per changed page.

## Cache warming

Warming schedules a crawl so the first real visitor does not pay for the render, on an hourly, twice-daily or daily schedule with traffic-pattern analysis.

Warm after a deploy or a bulk content change. Note that warming requests are the one exception to the no-query-string rule, since they are identified as warm requests.

## Conflicts

Run one full-page cache, never two. Another caching plugin active at the same time produces stale pages that neither plugin can explain, and the interaction changes with load. If you are migrating, deactivate the old one first, flush both, then activate this one.

Object caching, Redis or Memcached, is a different layer and coexists fine.
