# Beast Mode

Beast Mode defers JavaScript until the visitor interacts: every script tag except the whitelist gets `type="speedmate/javascript"`, and a click, scroll or keypress releases the queue in DOM order, with a five-second fallback.

It is the biggest single win in the plugin for Core Web Vitals, and the most likely thing to break your site. Both are true at once.

## What it typically breaks

| Symptom | Usually |
| --- | --- |
| A slider or carousel shows one slide, or a stack of unstyled images | The library initialises on `DOMContentLoaded`, which has already passed |
| Analytics reports far fewer visits | The tag fires only after interaction, so bounced visitors never count |
| A chat widget appears late or not at all | Third-party loader delayed |
| Above-the-fold animations do not run | Nothing has triggered the queue yet |
| A form does not validate or submit | Validation library still queued |
| Payment or embed iframes stay blank | Their loader is delayed |
| The cookie banner appears after a delay | **See below. This one is not just cosmetic** |

The pattern behind all of them: anything that must run **before** the visitor does something is the wrong candidate for a delay-until-interaction strategy.

## The consent banner is a special case

If your consent banner is delayed, then for the period before the first interaction the page is displayed **without the banner and without consent having been given**. If any other script in that window sets cookies or contacts a third party, you have collected data before consent.

That is a compliance problem rather than a visual bug, and it does not announce itself.

**Always whitelist the consent management script**, along with anything that depends on its decision. Then verify with the network panel that nothing third-party fires before the banner is answered.

## Finding what broke

1. **Turn on Preview Mode.** It applies Beast Mode for logged-in admins only, so you can test without affecting visitors. Do this first, always
2. **Open the console and the network panel**, then load the page without touching anything. Wait. What is missing before you interact is what you need to whitelist
3. **Whitelist by handle or URL pattern.** Script handles are the WordPress names, `jquery-core` and the like; URL patterns cover scripts a plugin prints inline or loads from a CDN
4. **Add one entry at a time and re-test.** Whitelisting everything that looks suspicious gets the site working and gives back the performance you were buying
5. **If whitelisting does not fix it**, turn Beast Mode off for that site and open an issue with the script involved. A script that breaks even when whitelisted is a bug worth knowing about

## A sensible whitelist to start from

Not a copy-paste list, because it depends on your stack, but the categories that almost always belong:

- **The consent manager**, for the reason above
- **Anything above the fold** that renders content rather than enhancing it
- **jQuery core**, if your theme's inline scripts assume it is already there
- **Analytics**, if accurate bounce measurement matters more to you than the milliseconds. This is a real trade, so make it deliberately

And the categories that are usually safe to delay: chat widgets, social embeds, heat-mapping, recommendation widgets, anything below the fold, anything the visitor cannot see until they scroll.

## Measuring the trade

Beast Mode improves the metrics that measure the main thread before interaction, which is most of what a lab test reports. It does not make the scripts cheaper: it moves their cost to the moment of the first click.

Test both: a synthetic run for the score, and a real interaction on a mid-range phone for what it feels like. A page that scores well and then stutters for a second when you first touch it has moved the problem rather than solved it.

## Safe Mode

If Beast Mode is too disruptive, Safe Mode keeps the rest: static HTML caching, lazy loading with dimension injection, GZIP, and LCP preloading. It is production-ready without the JavaScript deferral, and it is the right default for a site you cannot test exhaustively.
