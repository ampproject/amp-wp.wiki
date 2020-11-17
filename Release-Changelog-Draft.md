# 2.0.6

A month after the [2.0.5](https://github.com/ampproject/amp-wp/releases/tag/2.0.5) release, this 2.0.6 maintenance release includes minor bugfixes and enhancements. See [milestone](https://github.com/ampproject/amp-wp/milestone/46) with [4 issues](https://github.com/ampproject/amp-wp/issues?q=milestone%3Av2.0.6+is%3Aissue) and [15 PRs](https://github.com/ampproject/amp-wp/pulls?q=is%3Apr+milestone%3Av2.0.6). See also [full diff](https://github.com/ampproject/amp-wp/compare/2.0.5...2.0.6).

## Changelog

### CSS

* Support `@-moz-document url-prefix()` Firefox CSS hack by transforming into `@supports (-moz-appearance:meterbar)`. This fixes AMP-compatibility for Twenty Nineteen. This also fixes plugin suppression for blocks with Gutenberg 9.2.1. https://github.com/ampproject/amp-wp/pull/5530

### Embeds

* Re-register Facebook embed handler. https://github.com/ampproject/amp-wp/pull/5548
* Skip Facebook embed test if oEmbed endpoint is down. https://github.com/ampproject/amp-wp/pull/5528

### Sanitization & Validation

* Prevent generating invalid width/height for amp-iframe when fill layout is detected via inline style. https://github.com/ampproject/amp-wp/issues/5514, https://github.com/ampproject/amp-wp/pull/5513
* Raise validation error if width or height attribute is invalid. https://github.com/ampproject/amp-wp/pull/5516
* Fix typo `class-amp-iframe-sanitizer.php`. https://github.com/ampproject/amp-wp/pull/5522

### Settings Screen

* Improve logic around WP core file imports to prevent fatal error. https://github.com/ampproject/amp-wp/issues/5537, https://github.com/ampproject/amp-wp/pull/5539

### Routing

* Update `amp_is_available()` to check for cron & WP-CLI. https://github.com/ampproject/amp-wp/issues/5546, https://github.com/ampproject/amp-wp/pull/5547

### Infrastructure

* Add support for Composer v2. https://github.com/ampproject/amp-wp/pull/5543, https://github.com/ampproject/amp-wp/issues/5551, https://github.com/ampproject/amp-wp/pull/5568, https://github.com/ampproject/amp-wp/pull/5601
* Fix Travis build issues. https://github.com/ampproject/amp-wp/pull/5599
* Use patches from GitHub to patch PHP-CSS-Parser. https://github.com/ampproject/amp-wp/pull/5556
* Fix PHPUnit tests in WordPress 5.6-beta1. https://github.com/ampproject/amp-wp/pull/5531

### Mobile Redirection

* Prevent AMP-to-AMP linking for link with Mustache template variables. https://github.com/ampproject/amp-wp/pull/5509

### Optimizer

* Fix typo in readme. https://github.com/ampproject/amp-wp/pull/5535

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera) (schlessera), [Alberto Medina](https://github.com/amedina) (amedina), [Alex](https://github.com/Alexays) (Alexays), [Dominik Ritter](https://github.com/dritter) (dritter), [Ian Jenkins](https://github.com/jenkoian) (jenkoian), [James Osborne](https://github.com/jamesozzie) (jamesozzie), [John Watkins](https://github.com/johnwatkins0) (johnwatkins0), [Joshua Wold](https://github.com/jwold) (jwold), [Kasper Myram](https://github.com/kmyram) (kmyram), [Pascal Birchler](https://github.com/swissspidy) (swissspidy), [Pierre Gordon](https://github.com/pierlon) (pierlon), [Robert O'Rourke](https://github.com/roborourke) (roborourke), [Seamus Lee](https://github.com/seamuslee001) (seamuslee001), [Weston Ruter](https://github.com/westonruter) (westonruter)

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.0.6-built](https://github.com/ampproject/amp-wp/releases/tag/2.0.6-built).-->
