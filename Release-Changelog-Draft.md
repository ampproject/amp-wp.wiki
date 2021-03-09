# 2.0.11

A couple months after the [2.0.10](https://github.com/ampproject/amp-wp/releases/tag/2.0.10) release, this 2.0.11 release includes a few fixes, enhancements, and improved compatibility with WordPress 5.7. See [milestone](https://github.com/ampproject/amp-wp/milestone/51?closed=1) with [18 issues/PRs](https://github.com/ampproject/amp-wp/issues?q=+milestone%3Av2.0.11), and [full diff](https://github.com/ampproject/amp-wp/compare/2.0.10...2.0.11).

## Changelog

* Normalize string and number literals in script text contents for validation errors. This prevents scripts containing nonces, random numbers, and other variable content from continually generating never-before-seen validation errors. https://github.com/ampproject/amp-wp/issues/4753, https://github.com/ampproject/amp-wp/pull/5836
* Use `wp_robots()` instead of the now-deprecated `noindex()` in WP 5.7. https://github.com/ampproject/amp-wp/pull/5793
* Prevent fatal error when invoking `MonitorCssTransientCaching::process()` during WP Cron. https://github.com/ampproject/amp-wp/issues/5838, https://github.com/ampproject/amp-wp/pull/5841
* Fix `test_decorate_shortcode_and_filter_source` in WP 5.7-alpha after HTTPS migration commit. https://github.com/ampproject/amp-wp/pull/5837

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

Alain Schlesser (@schlessera)
Pierre Gordon (@pierlon)
Kasper Myram (@kmyram)
Weston Ruter (@westonruter)


, Alberto Medina (@amedina), David Riccitelli (@ziodave), John Watkins (@johnwatkins0),  naveen (@naveen17797), Pascal Birchler (@swissspidy), , 

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.0.11-built](https://github.com/ampproject/amp-wp/releases/tag/2.0.11-built).-->
