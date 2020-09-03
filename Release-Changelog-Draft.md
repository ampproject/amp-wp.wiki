# 2.0.1

This release follows up on [2.0.0](https://github.com/ampproject/amp-wp/releases/tag/2.0.0), fixing a few issues reported in that release as well as making a few other enhancements. 

For the full list of issues and pull requests in this release, please see the [2.0.1 milestone](https://github.com/ampproject/amp-wp/milestone/41?closed=1), with [9 closed issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av2.0.1+is%3Aclosed) and [14 merged pull requests](https://github.com/ampproject/amp-wp/pulls?q=is%3Apr+milestone%3Av2.0.1+is%3Amerged). See [full diff of changes](https://github.com/ampproject/amp-wp/compare/2.0.0...2.0.1). 

## Changelog

* Disable AMP Developer Tools by default when a site is in Reader mode; add `amp_dev_tools_user_default_enabled` filter to override whether DevTools enabled by default. https://github.com/ampproject/amp-wp/issues/5286, https://github.com/ampproject/amp-wp/pull/5333
* Fix enabling AMP-to-AMP linking when mobile redirection is active. https://github.com/ampproject/amp-wp/pull/5323
* Catch exceptions thrown during AMP post-processing and show WordPress error screen with `500 Internal Server Error` response. Show the exception details including stacktrace when `WP_DEUBG_DISPLAY` is enabled; emit to PHP error log if fatal error logging is enabled. Also provide link to go to non-AMP version when in Transitional or Reader mode. https://github.com/ampproject/amp-wp/issues/5315, https://github.com/ampproject/amp-wp/pull/5320
* Let "Review issues" link in block editor warning notice for AMP validation error open in new tab. https://github.com/ampproject/amp-wp/pull/5319
* Prevent excessive regular expression backtracking when purging obsolete `data-amp-*` attributes when editing very long posts in the block editor. https://github.com/ampproject/amp-wp/issues/5308, https://github.com/ampproject/amp-wp/pull/5313 
* Apply post-processing if `html` tag contains `amp` attribute, not only if templates fire head/footer template actions. https://github.com/ampproject/amp-wp/issues/5314, https://github.com/ampproject/amp-wp/pull/5316
* Accept removal of AMP-invalid `@-moz-document` CSS at-rules in Twenty Nineteen which were added in WP 5.5. This is a temporary workaround while waiting for https://github.com/ampproject/amphtml/issues/26406. https://github.com/ampproject/amp-wp/issues/5302, https://github.com/ampproject/amp-wp/pull/5305
* Expand regular expression matching for Pinterest oEmbed URLs. https://github.com/ampproject/amp-wp/issues/5291, 
https://github.com/ampproject/amp-wp/pull/5299
* Ensure `AMP_QUERY_VAR` is defined for plugins that expect it (e.g. to sniff for presence of AMP plugin). https://github.com/ampproject/amp-wp/issues/5290, https://github.com/ampproject/amp-wp/pull/5294
* Fix supplying schema for AMP options REST API endpoint. https://github.com/ampproject/amp-wp/issues/5281, https://github.com/ampproject/amp-wp/pull/5283
* Hide label for "Hide Controls" button in Customizer, and improve positioning of legacy AMP toggle. https://github.com/ampproject/amp-wp/issues/5252, https://github.com/ampproject/amp-wp/pull/5284
* Docs: Fix filtering of internal and deprecated elements during file parsing. https://github.com/ampproject/amp-wp/pull/5301
* Make detection of invalid sizes/media attributes stricter. https://github.com/ampproject/amp-wp/pull/5287
* Print `amp-default.css` via `amp_post_template_css` action instead of in overridable `style.php` AMP legacy template. https://github.com/ampproject/amp-wp/pull/5282

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera) (schlessera), [Alberto Medina](https://github.com/amedina) (amedina), [Brandon Payton](https://github.com/brandonpayton) (brandonpayton), [Daniele Scasciafratte](https://github.com/Mte90) (Mte90), [Fellyph Cintra](https://github.com/fellyph) (fellyph), [James Osborne](https://github.com/jamesozzie) (jamesozzie), [Jaroslav Polakovič](https://github.com/dero) (dero), [John Watkins](https://github.com/johnwatkins0) (johnwatkins0), [Joshua Wold](https://github.com/jwold) (jwold), [Kasper Myram](https://github.com/kmyram) (kmyram), [Pascal Birchler](https://github.com/swissspidy) (swissspidy), [Pierre Gordon](https://github.com/pierlon) (pierlon), [Renee Johnson](https://github.com/ernee) (ernee),  [roo2](https://github.com/roo2, [Weston Ruter](https://github.com/westonruter) (westonruter)

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

To install as a Git submodule, consider [2.0.1-built](https://github.com/ampproject/amp-wp/releases/tag/2.0.1-built).