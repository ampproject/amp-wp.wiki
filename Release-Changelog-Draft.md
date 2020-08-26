# 2.0.0-RC2

This is the second release candidate for v2.0. For an in-depth overview of the changes in v2.0 as a whole, please see the [v2.0.0-beta1 release notes](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta1) as well the [v2.0.0-beta2](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta2), [v2.0.0-beta3](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta3), and [v2.0.0-RC1](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-RC1) changelogs.

Since the first release candidate beta, an additional [6 issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av2.0+closed%3A2020-08-15T04%3A00%3A00Z..2020-08-26T00%3A30%3A00Z) have been closed and [15 pull requests](https://github.com/ampproject/amp-wp/pulls?q=milestone%3Av2.0+is%3Amerged+-label%3Adependencies+merged%3A2020-08-15T04%3A00%3A00Z..2020-08-26T00%3A30%3A00Z) have been merged. For the entirety of what is coming in this release, see the [2.0 milestone](https://github.com/ampproject/amp-wp/milestone/28).

Please [report](https://github.com/ampproject/amp-wp/issues/new/choose) any [issues](https://github.com/ampproject/amp-wp/issues) you encounter while testing! **The scheduled release date for v2.0.0 final is August ~18th~ ~25th~ _26th_.**

## Changelog

### Reader Mode

* Facilitate themes marking themselves as AMP-compatible. In addition using the `amp_reader_themes` filter in a plugin to add themes to the list of Reader themes, installed themes can include themselves in the list by adding `AMP: true` to their `style.css`. Additionally, they can provide a `screenshot-mobile.png` (or `screenshot-mobile.jpg`) alongside the theme's normal `screenshot.png` for better presentation in the list of Reader themes. https://github.com/ampproject/amp-wp/issues/5222, https://github.com/ampproject/amp-wp/pull/5230
* Make homepage, description, and name all optional fields for Reader themes. https://github.com/ampproject/amp-wp/pull/5212
* The old legacy Reader mode templates from v0.3 are now marked as deprecated. So if you're using `amp_backcompat_use_v03_templates()`, then you should really be migrating to using the current legacy Reader templates, or better still switch to using Reader themes. https://github.com/ampproject/amp-wp/pull/5218

### Settings Screen and Onboarding Wizard

* Restore Analytics admin menu item to link to jump to expanded Analytics drawer on settings screen. https://github.com/ampproject/amp-wp/issues/5190, https://github.com/ampproject/amp-wp/pull/5216
* Improve placement of buttons in onboarding wizard on mobile viewports. https://github.com/ampproject/amp-wp/issues/5193, https://github.com/ampproject/amp-wp/pull/5211
* Onboarding wizard: reduce size height of navigation bar at smaller widths. https://github.com/ampproject/amp-wp/issues/5234, https://github.com/ampproject/amp-wp/pull/5235

### Analytics

* Add analytics vendor type checking; rewrite documentation in Analytics section. https://github.com/ampproject/amp-wp/pull/5199
* Improve `amp-analytics` guidance when `googleanalytics` or `gtag` are selected. https://github.com/ampproject/amp-wp/pull/5200

### Initialization

* Eliminate regex used to determine if content from output buffer is a valid HTML document since done actions now used. https://github.com/ampproject/amp-wp/pull/5217
* Abort AMP post-processing if an expected template actions are not triggered (e.g. `wp_head` and `wp_footer`). https://github.com/ampproject/amp-wp/pull/5202

### Mobile Redirection

* Defer mobile redirection to end of `template_redirect` action. https://github.com/ampproject/amp-wp/pull/5203
* Ensure non-AMP link in paired browsing does not redirect to AMP version. https://github.com/ampproject/amp-wp/pull/5214

### Documentation and PHP API

* Add `@internal` phpdoc tags to all classes, functions, and hooks not intended for developers to use. https://github.com/ampproject/amp-wp/issues/5119, https://github.com/ampproject/amp-wp/pull/5218
* The function `is_amp_endpoint()` has been renamed as AMP-prefixed `amp_is_request()` and `post_supports_amp()` has been renamed as `amp_is_post_supported()`. The old non-prefixed versions still exist, but they are soft-deprecated as aliases and won't be raising deprecation warnings. https://github.com/ampproject/amp-wp/pull/5218, https://github.com/ampproject/amp-wp/pull/5231
* The misnamed `amp_frontend_show_canonical` filter is also now marked as deprecated. https://github.com/ampproject/amp-wp/pull/5218

### Misc

* Amend `amp_get_current_url()` to return null if the home URL cannot be parsed. https://github.com/ampproject/amp-wp/issues/5051, https://github.com/ampproject/amp-wp/pull/5219
* Apply `https_local_ssl_verify` filters for `sslverify` in validation loopback requests. https://github.com/ampproject/amp-wp/issues/2287, https://github.com/ampproject/amp-wp/pull/5237

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera) (schlessera), [Alberto Medina](https://github.com/amedina) (amedina), [John Watkins](https://github.com/johnwatkins0) (johnwatkins0), [Joshua Wold](https://github.com/jwold) (jwold), [Kasper Myram](https://github.com/kmyram) (kmyram), [Pierre Gordon](https://github.com/pierlon) (pierlon), [Weston Ruter](https://github.com/westonruter) (westonruter)

## Installation

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

To install as a Git submodule, consider [2.0.0-RC1-built](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-RC1-built).