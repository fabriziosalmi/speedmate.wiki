# SpeedMate Wiki

A WordPress performance plugin: static HTML caching, media optimisation, and JavaScript deferral.

The [documentation site](https://fabriziosalmi.github.io/speedmate/) is the reference, with sixteen pages across the guide, features, configuration, API and development sections. This wiki covers the operational questions it leaves open: **which requests actually get cached**, **what Beast Mode breaks**, and how to tell.

## Pages

- **[What gets cached](What-Gets-Cached)**: the rules a request must pass, read from the code, and three consequences that surprise people
- **[Beast Mode](Beast-Mode)**: what deferring JavaScript until first interaction breaks, how to find it, and one case where it is a compliance problem rather than a bug
- **[Server setup](Server-Setup)**: Apache, Nginx, permissions, multisite, and how to prove the cache is working
- **[FAQ](FAQ)**

## Reference

[Getting started](https://fabriziosalmi.github.io/speedmate/guide/getting-started) · [Static cache](https://fabriziosalmi.github.io/speedmate/features/static-cache) · [Beast Mode](https://fabriziosalmi.github.io/speedmate/features/beast-mode) · [Settings](https://fabriziosalmi.github.io/speedmate/config/settings) · [WP-CLI](https://fabriziosalmi.github.io/speedmate/api/wp-cli) · [REST API](https://fabriziosalmi.github.io/speedmate/api/rest-api) · [Multisite](https://fabriziosalmi.github.io/speedmate/config/multisite)

## Two things to check first

**Does your site use accented or non-ASCII slugs?** URLs containing anything outside letters, digits, `/`, `-` and `_` are refused by the path sanitiser, so those pages are **never cached**. On an Italian, German, French or Spanish site with natural-language permalinks, that can be most of the site. Details in [What gets cached](What-Gets-Cached).

**Does your theme serve different HTML to mobile?** The cache path has no mobile variation, so mobile and desktop visitors share one cached file. With a responsive theme this is correct and efficient. With a theme that renders different markup per device, the first visitor's version is served to everyone.
