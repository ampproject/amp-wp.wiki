# v1.2.1-beta1

This is the first beta of version 1.2.1 of the AMP plugin.

For the full list of issues and pull requests in this release, please see the [1.2.1 milestone](https://github.com/ampproject/amp-wp/milestone/19?closed=1), with over 120 issues and pull requests. The major highlights in this release include:

## AMP Stories

To summarize the story editor changes in this release:

* Added a new option to [export a story](https://amp-wp.org/documentation/amp-stories/exporting-stories/) as a portable ZIP archive.
* The editor now ensures that only media files with the correct mime types can be uploaded.
* Added an option to turn off captions for videos.
* Internationalization improvements to make translation eaiser.
* Various styling improvements in the editor UI.
* Improved UX of the template inserter.
* Fixed an edge case in the Latest Stories block.
* Various fixes around block resizing and font size calculations.
* Fixed an issue where HTML was erroneously stripped for users with Author role.

This release's focus was on further improving the AMP Stories experience and fixing the most pressing issues that came up since 1.2.0.

See the [410+ issues and pull requests](https://github.com/ampproject/amp-wp/issues?utf8=%E2%9C%93&q=milestone%3Av1.2+is%3Aclosed+label%3A%22AMP+Stories%22) in this release for stories.

## Website Mode Updates

### Embeds

* Improve Soundcloud embeds to support playlists, improve layout, and add a fallback. https://github.com/ampproject/amp-wp/issues/2715
* Improve support for Facebook widget layout. https://github.com/ampproject/amp-wp/pull/2776

### CSS Handling

* Prevent tree-shaking dynamic class names for `amp-date-picker`. https://github.com/ampproject/amp-wp/issues/2658
* Fix conversion of CSS selectors when HTML tag maps to multiple AMP tags. https://github.com/ampproject/amp-wp/issues/2792

### Developer Improvements

* Fixes compatibility with other plugins and older WordPress installations by correcting the polyfills for WordPress 4.9. https://github.com/ampproject/amp-wp/issues/2679
* Added a new `amp_post_template_body_open` hook to the Reader mode template. https://github.com/ampproject/amp-wp/pull/1143

### Validation Changes

* Guard against infinite recursion when matching a theme source. https://github.com/ampproject/amp-wp/issues/2547
* Prevent errors around handling validation of widgets. https://github.com/ampproject/amp-wp/issues/2698
* Improve handling of iframes. https://github.com/ampproject/amp-wp/pull/2712

### Themes and Templates

* Fixes a regression with using Reader mode in combination with an AMP-compatible theme. https://github.com/ampproject/amp-wp/issues/2753
* Improved featured image handling and cropping. https://github.com/ampproject/amp-wp/pull/2711
* Add support for looping video headers. https://github.com/ampproject/amp-wp/pull/2642

## Infrastructure, Technical Debt, and Code Cleanup

* Made sure the main plugin file is still parseable on PHP 5.2+. https://github.com/ampproject/amp-wp/pull/2766
* Major code readability and maintainability improvements. https://github.com/ampproject/amp-wp/pull/2493
* Converted all of the PHP source code to use short array syntax. https://github.com/ampproject/amp-wp/pull/2767

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alberto Medina](https://github.com/amedina), [Cathi Bosco](https://github.com/cathibosco), [Claudio Sossi](https://github.com/csossi), [Dawid Młynarz](https://github.com/dawidmlynarz), [Mackenzie Hartung](https://github.com/MackenzieHartung), [Miina Sikk](https://github.com/miina), [Pascal Birchler](https://github.com/swissspidy), [Ryan Kienstra](https://github.com/kienstra) [Thierry Muller](https://github.com/ThierryA), and [Weston Ruter](https://github.com/westonruter).

<!--To install as a Git submodule, consider [1.2.1-beta1-built](https://github.com/ampproject/amp-wp/releases/tag/1.2.1-beta1-built).-->

# v1.2

For the full list of issues and pull requests in this release, please see the [1.2 milestone](https://github.com/ampproject/amp-wp/milestone/13?closed=1), with nearly 500 issues and pull requests. The major highlights in this release include:

## AMP Stories

By far the biggest feature of this release is the introduction of the [AMP Stories](https://amp.dev/about/stories) experience: stories is a visual storytelling format for the open web which immerses your readers in fast-loading, full-screen, and visually rich experiences. A new Story post type has been added along with an editor built on top of WordPress's block editor ([Gutenberg](https://github.com/WordPress/gutenberg)). The AMP plugin can now be used exclusively for creating stories without having to use AMP for the rest of your website. You can use AMP for stories, AMP for your website, or both.

For an overview of the editor for AMP Stories, please see the [AMP Stories Experimental docs](https://github.com/ampproject/amp-wp/wiki/AMP-Stories-Experimental). To summarize the story editor capabilities in this release: 

* Multiple story pages can be added in a horizontal editing interface. 
* Pages can be reordered with drag and drop.
* Text block (the default instead of Paragraph) allows for text to automatically resize to fit the container.
* Text block can be styled from among 40 font families.  
* Blocks can be dragged and rotated anywhere on a page, with ability to move in front of or behind other blocks.
* Pre-composted page templates are available in addition to inserting blank pages.
* Text block can have varying background color opacity.
* Blocks on a given page are listed in a persistent table of contents (with drag and drop).
* Story pages can have background video or image (with focal point).
* Pages can have a solid background color or gradient, including opacity for overlaying background image/video.
* A Call-to-Action block can be added to a page with a link to another webpage for more information.
* Further blocks are available for automatically including the story title, author, and publish date in the page.
* Blocks can be animated to appear on the page, with controls over the speed, duration, and order.
* Pages can be set to automatically advance to the next page, including after a specific duration or when media has finished playing.
* Stories can be embedded in other posts via the regular embed block or via the Latest Stories block.  
* An RSS feed for stories is automatically added to ensure stories are discoverable.
* Filters for adding auto-ads (`amp_story_auto_ads_configuration`) and opting-in to landscape support (`amp_story_supports_landscape`). 

See the [410+ issues and pull requests](https://github.com/ampproject/amp-wp/issues?utf8=%E2%9C%93&q=milestone%3Av1.2+is%3Aclosed+label%3A%22AMP+Stories%22) in this release for stories.

Note that [Gutenberg](https://wordpress.org/plugins/gutenberg/) 5.8+ is required to enable the Stories experience; this is because the AMP Stories editor uses brand new features of WordPress's block editor which are not yet in a WordPress core release.

## Website Mode Updates

There is a full list of [75+ issues and pull requests](https://github.com/ampproject/amp-wp/issues?q=milestone%3Av1.2+is%3Aclosed+-label%3A%22AMP+Stories%22+sort%3Aupdated-asc) for AMP websites, but the highlights are as follows.

### Themes and Templates

* Rebrand “Native” mode to “Standard” mode, following rebranding of Classic to Reader, and Paired to Transitional. https://github.com/ampproject/amp-wp/issues/2507 
* Always allow switching between Standard, Transitional, and Reader modes, but default to mode defined by theme. https://github.com/ampproject/amp-wp/pull/2622, https://github.com/ampproject/amp-wp/pull/2550.
* Add theme compat for Twenty Ten, Twenty Eleven, Twenty Twelve, Twenty Thirteen, and Twenty Fourteen. https://github.com/ampproject/amp-wp/pull/2407, https://github.com/ampproject/amp-wp/pull/1873, https://github.com/ampproject/amp-wp/pull/2476
* Staticize emoji images in AMP pages instead of just removing emoji handling. https://github.com/ampproject/amp-wp/pull/2348
* Add edit warning to phpdoc file header for template files. https://github.com/ampproject/amp-wp/pull/2497
* Improve form handling when submission handler does no redirection. https://github.com/ampproject/amp-wp/pull/2425
* Add support in nav-menu-toggle-sanitizer for nav_container to be either the body or root element. https://github.com/ampproject/amp-wp/pull/2327
* Prevent sending response through post-processor if Content-Type is not text/html. https://github.com/ampproject/amp-wp/pull/2536

### Editor Improvements

* Add warning when featured image does not meet Google Search requirements. https://github.com/ampproject/amp-wp/issues/1812
* Fix block-level warnings for validation errors fail to update without user interaction. https://github.com/ampproject/amp-wp/issues/2127

### Validation Changes

* Improve validation of the nodes in the head. https://github.com/ampproject/amp-wp/pull/2420
* Enforce unique constraints from validator. https://github.com/ampproject/amp-wp/pull/2451 
* Updated spec to AMP v1905292322390. https://github.com/ampproject/amp-wp/pull/2537
* Suppress admin bar from being shown during validation requests. https://github.com/ampproject/amp-wp/pull/2500

### CSS Handling

* Account for toggleClass when obtaining used class names for tree shaking. https://github.com/ampproject/amp-wp/pull/2328
* Introduce stylesheet prioritization when determining which to concatenate, ensuring the all important theme's stylesheet is retained; automatically exclude admin bar CSS is excessive. https://github.com/ampproject/amp-wp/pull/2346, https://github.com/ampproject/amp-wp/pull/2405
* Always perform CSS tree shaking, regardless of total size. https://github.com/ampproject/amp-wp/pull/2508

### Embeds

* Add first-party support for Crowdsignal poll/survey oEmbeds. https://github.com/ampproject/amp-wp/pull/1929
* Use amp-embedly-card instead of amp-reddit to work around resizing issue. https://github.com/ampproject/amp-wp/pull/2339
* Fix layout of Gallery as amp-carousel. https://github.com/ampproject/amp-wp/pull/2505
* Remove obsolete Jetpack and WPCOM files. https://github.com/ampproject/amp-wp/pull/1925

### Developer Improvements

* Complete refactor of JavaScript code, improvements to architecture. https://github.com/ampproject/amp-wp/pull/2000, https://github.com/ampproject/amp-wp/pull/2056.  
* Add stylelint. https://github.com/ampproject/amp-wp/pull/2463
* Add npm lint commands for PHP, JS, and CSS.
* Add JavaScript tests. https://github.com/ampproject/amp-wp/issues/2121
* Prevent sending 304 Not Modified responses during development. https://github.com/ampproject/amp-wp/pull/2153 
* Speed up PHPCS. https://github.com/ampproject/amp-wp/pull/2292
* Update Travis CI configuration. https://github.com/ampproject/amp-wp/pull/2408
* Measure code coverage. https://github.com/ampproject/amp-wp/pull/2434

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alberto Medina](https://github.com/amedina), [Anne Louise Currie](https://github.com/alcurrie), [Cathi Bosco](https://github.com/cathibosco), [Claudio Sossi](https://github.com/csossi), [Dawid Młynarz](https://github.com/dawidmlynarz), [Felix Arntz](https://github.com/felixarntz), [Jacob Schweitzer](https://github.com/jacobschweitzer), [Joshua Wold](https://github.com/jwold), [Leo Postovoit](https://github.com/postphotos), [Mackenzie Hartung](https://github.com/MackenzieHartung), [Miina Sikk](https://github.com/miina), [Mike Crantea](https://github.com/mehigh), [Pascal Birchler](https://github.com/swissspidy), [Ryan Kienstra](https://github.com/kienstra), [Shannon MacMillan](https://github.com/bluestormcreative), [Thierry Muller](https://github.com/ThierryA), and [Weston Ruter](https://github.com/westonruter).

<!--To install as a Git submodule, consider [1.2-built](https://github.com/ampproject/amp-wp/releases/tag/1.2-built).-->

# v1.2-RC1

This is the first release candidate of the AMP plugin with AMP Stories editor. For an overview of the editor for AMP Stories, please see the [AMP Stories Experimental docs](https://github.com/ampproject/amp-wp/wiki/AMP-Stories-Experimental).

For AMP Stories, there have been [36+ pull requests](https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Amerged+merged%3A2019-06-05T00%3A30%3A00Z..2019-06-14T18%3A30%3A00Z+milestone%3Av1.2+label%3A%22AMP+Stories%22) merged since [1.2-beta2](https://github.com/ampproject/amp-wp/releases/tag/1.2-beta2). Some changes to highlight include:

* AMP Stories can now be used exclusively, without needing to also use AMP for the rest of the website. The AMP settings screen now has checkboxes for the “Website” and “Stories” experiences, allowing you to pick which are appropriate for your site. The Stories experience is marked as _BETA_ because this feature is new and much more is planned than is included in this MVP [first release](https://github.com/ampproject/amp-wp/issues?q=is%3Aopen+is%3Aissue+label%3A%22AMP+Stories%22), not mentioning improvements to come from user feedback. See https://github.com/ampproject/amp-wp/issues/2470, https://github.com/ampproject/amp-wp/pull/2550.
* Allow dragging of entire blocks, eliminating the drag handle. See https://github.com/ampproject/amp-wp/pull/2389.
* Add story page templates for fandom vertical. See https://github.com/ampproject/amp-wp/pull/2479.
* Improve "Resolve Block" flow when block validation errors occur. See https://github.com/ampproject/amp-wp/pull/2484.
* Add a new image size that is optimized for the story page height, eliminating the use of the oversized `full` image, and thus saving bandwidth. Add warning when adding a video to a page background when it is larger than 1MB per second. See https://github.com/ampproject/amp-wp/pull/2509.
* Fix ability to duplicate story pages. See https://github.com/ampproject/amp-wp/pull/2540.
* Let newly-added blank pages omit the initial Text block that is present when starting new stories. See https://github.com/ampproject/amp-wp/pull/2633.

👉 Please note that old stories authored in previous releases will likely appear with block validation errors in the editor. This is because the block format has been in flux during development, but once 1.2 stable is released then backwards compatibility for old block formats will be maintained.

For general AMP changes, there have been [15+ pull requests](https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Amerged+merged%3A2019-06-05T00%3A30%3A00Z..2019-06-14T18%3A30%3A00Z+milestone%3Av1.2+-label%3A%22AMP+Stories%22) merged since 1.2-beta2. Some changes to highlight include:

* The “Native” mode has been renamed as “Standard”. This is the AMP-first website experience, where the “Transitional” mode is paired AMP scheme that can be used on the road to going AMP-first. The Reader mode remains as is with its classic templates. See https://github.com/ampproject/amp-wp/issues/2507, https://github.com/ampproject/amp-wp/pull/2550.
* Always allow switching between Standard, Transitional, and Reader modes even on sites that are defined with `amp` theme support; the default mode will correspond to what the theme defines (with `add_theme_support('amp')` defaulting to Standard, and `add_theme_support('amp', ['paired' => true])` defaulting to Transitional), but the user can always override based on their site's needs. See https://github.com/ampproject/amp-wp/issues/2312, https://github.com/ampproject/amp-wp/pull/2550, https://github.com/ampproject/amp-wp/pull/2622.
* Suppress admin bar from being shown during validation requests. See https://github.com/ampproject/amp-wp/pull/2500.
* Always perform CSS tree shaking, regardless of total size. This removes the tree shaking checkbox from the admin screen. See https://github.com/ampproject/amp-wp/pull/2508. See https://github.com/ampproject/amp-wp/pull/2536.
* Update AMP validator spec to v1905292322390. See https://github.com/ampproject/amp-wp/pull/2537.
* Prevent sending response through post-processor if Content-Type is not text/html. This fixes integration with plugins that generate non-HTML templates, like XML sitemaps. See https://github.com/ampproject/amp-wp/pull/2536.
* Fix layout of Gallery as amp-carousel. See https://github.com/ampproject/amp-wp/pull/2505.

Please review the [v1.2 milestone](https://github.com/ampproject/amp-wp/milestone/13) for what else to expect in the subsequent stable release.

To test AMP Stories, you will need the latest version of the [Gutenberg plugin](https://wordpress.org/plugins/gutenberg/) installed (v5.8+ specifically), since the AMP Stories editor uses bleeding-edge features of WordPress's block editor which are not yet in a WordPress core release. You can then install the `amp.zip` build below by [uploading it in the WordPress admin](https://codex.wordpress.org/Plugins_Add_New_Screen#Upload_Plugins). Once active, enable the AMP Stories feature from the AMP admin settings screen.

<!--To install as a Git submodule, consider [1.2-RC1-built](https://github.com/ampproject/amp-wp/releases/tag/1.2-RC1-built).-->

_The 1.2 stable release is due by June 20th, 2019._

# v1.1

For the full list of issues and pull requests in this release, please see the [1.1 milestone](https://github.com/ampproject/amp-wp/milestone/10?closed=1).

## Headline Changes

* Fixed AMP compatibility with Twenty Nineteen theme (via tree shaking improvements, see CSS Processing below).
* Introduce theme support flags to streamline implementation of nav menu mobile toggle and submenu dropdowns. See https://github.com/ampproject/amp-wp/pull/1745, https://github.com/ampproject/amp-wp/pull/1986. Props felixarntz.
* Definitively fix issues with images in AMP not visually matching non-AMP version (e.g. with stretching or oversizing). See https://github.com/ampproject/amp-wp/pull/2036. Props westonruter.
* Add support for service worker installed via [PWA feature plugin](https://github.com/xwp/pwa-wp/); extend service worker to cache AMP CDN assets, cache Google Fonts, and cache images (following AMP by Example). See https://github.com/ampproject/amp-wp/pull/1261, https://github.com/ampproject/amp-wp/pull/2070, https://github.com/ampproject/amp-wp/pull/2074, https://github.com/ampproject/amp-wp/pull/2134. Props westonruter, felixarntz.
* Rebrand Paired mode as Transitional mode; update descriptions for Native and Transitional modes. See https://github.com/ampproject/amp-wp/pull/2034, https://github.com/ampproject/amp-wp/pull/2089, https://github.com/ampproject/amp-wp/pull/2116, https://github.com/ampproject/amp-wp/pull/2135. Props felixarntz, westonruter, albertomedina.
* Rebrand Classic mode as Reader mode; add optional “Exit Reader Mode” link to header. See https://github.com/ampproject/amp-wp/pull/2034. Props felixarntz, westonruter.

## Conversion Sanitizers and Embed Handlers

* Expand and fix conversion of Facebook embeds. See https://github.com/ampproject/amp-wp/pull/1956. Props westonruter.
* Enqueue component scripts for attributes that require extensions (e.g. `amp-lightbox-gallery` for `amp-img[lightbox]`). See https://github.com/ampproject/amp-wp/pull/1855. Props westonruter.
* Add `noscript` fallbacks for `amp-img`, `amp-audio`, `amp-video`, and `amp-iframe` (containing the original non-AMP elements); improve `audio` conversion to `amp-audio`; add AMP `[fallback]` for `amp-audio`/`amp-video`. See https://github.com/ampproject/amp-wp/pull/1861, https://github.com/ampproject/amp-wp/pull/1913. Props westonruter.
* Prevent doubling of validation errors for `noscript` fallbacks; introduce `add_noscript_fallback` sanitizer param to control whether fallbacks are added; prevent using `img` as `noscript` if it uses the HTTP protocol. See https://github.com/ampproject/amp-wp/pull/2131. Props westonruter, felixarntz.
* Introduce filter to normalize image URLs used for dimension extraction. See https://github.com/ampproject/amp-wp/pull/1960. Props alexrah, westonruter.
* Make element IDs unique in cloned elements for sticky nav menu in Twenty Seventeen. See https://github.com/ampproject/amp-wp/pull/2009. Props westonruter.
* Add support for Archives widget block when displaying as dropdown; fix display of Categories block. See https://github.com/ampproject/amp-wp/pull/2018. Props westonruter.
* Prevent over-eager removal of parents of invalid elements by considering attributes. See https://github.com/ampproject/amp-wp/pull/2051. Props westonruter.
* Eliminate comments walker in favor of comments sanitizer. See https://github.com/ampproject/amp-wp/pull/1878. Props swissspidy, westonruter.
* Prevent placeholder blocks for audio and image from causing validation errors. See https://github.com/ampproject/amp-wp/pull/2090. Props westonruter.

## Theme Support

* Fix ambiguity in matching templates by incorporating template priority order from core. See https://github.com/ampproject/amp-wp/pull/1938. Props westonruter.
* Use same regex as WordPress for template hierarchy filters. See https://github.com/ampproject/amp-wp/pull/1876. Props swissspidy.
* Add prototype service worker streaming for AMP documents. See https://github.com/ampproject/amp-wp/pull/1503. Props westonruter.
* Prevent serving AMP for post embeds. See https://github.com/ampproject/amp-wp/pull/1934. Props westonruter.

## Reader Mode

* Add CSS style to support RTL language in frontend. See https://github.com/ampproject/amp-wp/pull/1674. Props mostafaabd.
* Remove Merriweather font in favor of Georgia, eliminating external stylesheet to improve performance. See https://github.com/ampproject/amp-wp/pull/1748. Props westonruter.
* Remove “Powered by WordPress” in classic footer template. See https://github.com/ampproject/amp-wp/pull/1837. Props westonruter.

## URLs

* Use more permanent redirects for AMP URLs. See https://github.com/ampproject/amp-wp/pull/1857. Props westonruter.
* Add `ETag` to post-processor response with support for 304 status. See https://github.com/ampproject/amp-wp/pull/1481. Props westonruter.
* Add double quotes around the `ETag` header value; recognize multiple quoted `ETag`s in `If-None-Match` header. See https://github.com/ampproject/amp-wp/pull/1829. Props ataylorme, westonruter.
* Use of use `home_url()` instead of `site_url()` where applicable. See https://github.com/ampproject/amp-wp/pull/1816. Props felixarntz, westonruter.
* Avoid infinite URL space under `/amp/` endpoint in classic mode. See https://github.com/ampproject/amp-wp/pull/1846. Props westonruter.

## Validation and Compatibility Tool

* Add source information for Embeds; discontinue extracting iframe from paragraphs. See https://github.com/ampproject/amp-wp/pull/1468. Props westonruter.
* Add Must-Use Plugins source in summaries. See https://github.com/ampproject/amp-wp/pull/1469. Props westonruter.
* Improve AMP validation performance by not needlessly doing output buffering on filter calls. See https://github.com/ampproject/amp-wp/pull/1795. Props westonruter, felixarntz.
* Improve validation of children. See https://github.com/ampproject/amp-wp/pull/1860. Props miina, westonruter.

## CSS Processing

* Add attribute-based CSS selector tree shaking. See https://github.com/ampproject/amp-wp/pull/2080. Props westonruter.
* Expand externalization of `data:` URLs in `@font-face` rules, which further reduces total CSS in Twenty Nineteen. See https://github.com/ampproject/amp-wp/pull/2079. Props westonruter.
* Fix tree shaking for dynamically-added class names. See https://github.com/ampproject/amp-wp/pull/1959. Props westonruter.
* Add tree shaking for `:lang()` selectors. See https://github.com/ampproject/amp-wp/pull/1901. Props westonruter.
* Prevent tree-shaking class names for `amp-geo` when component on page. See https://github.com/ampproject/amp-wp/pull/2017. Props westonruter.
* Prevent erroneously converting `form` to `amp-form` in CSS selectors. See https://github.com/ampproject/amp-wp/pull/2130. Props westonruter.
* Strip old-school CDATA and HTML comments from XHTML-compatible style elements. See https://github.com/ampproject/amp-wp/pull/1844. Props westonruter.
* Suppress `style[amp-custom]` manifest HTML comment when not `WP_DEBUG`. See https://github.com/ampproject/amp-wp/pull/1843. Props westonruter, swissspidy.
* Exclude duplicate stylesheets from `amp-custom` style manifest. See https://github.com/ampproject/amp-wp/pull/1858. Props westonruter.
* Fall-back to HTTP request whenever stylesheet is not found locally or a dynamic resource. See https://github.com/ampproject/amp-wp/pull/1852. Props westonruter, felixarntz.
* Improve grammar in description of tree shaking option. See https://github.com/ampproject/amp-wp/pull/1802. Props danielmcclure.

## Infrastructure, Technical Debt, and Code Cleanup

* Update coding standards and fix all violations. See https://github.com/ampproject/amp-wp/pull/1810. Props felixarntz, westonruter.
* Check if `WP_CLI` is defined and true before registering a WP-CLI command. See https://github.com/ampproject/amp-wp/pull/1746. Props srtfisher.
* Work around edge case combination of PHP 7.2+ with old ICU version. See https://github.com/ampproject/amp-wp/pull/1987. Props swissspidy.
* Fix tests in environments where custom content directory is set and `WP_HOME`/`WP_SITEURL` is defined. See https://github.com/ampproject/amp-wp/pull/1848. Props westonruter, felixarntz.
* Instruct wp-dev-lib to check all files not just those in patch. See https://github.com/ampproject/amp-wp/pull/1822. Props westonruter.
* Drop unnecessary `sanitize_hex_color()` polyfill. See https://github.com/ampproject/amp-wp/pull/1817. Props felixarntz.
* Remove unused `$args` variable. See https://github.com/ampproject/amp-wp/pull/1835. Props paulschreiber.
* Use constants instead of strings in `AMP_Post_Meta_Box::sanitize_status()`. See https://github.com/ampproject/amp-wp/pull/1805. Props paulschreiber.
* Add required PHPUnit testsuite name. See https://github.com/ampproject/amp-wp/pull/1875. Props swissspidy.
* Add Security Disclosures section from amphtml project to `contributing.md`. See https://github.com/ampproject/amp-wp/pull/1854. Props westonruter.
* Run tests using PHP 7.3 on Travis CI. See https://github.com/ampproject/amp-wp/pull/1818. Props swissspidy.
* Update `install-wp-tests.sh`. See https://github.com/ampproject/amp-wp/pull/2027. Props swissspidy.
* Discontinue showing theme support admin pointer in 1.1. See https://github.com/ampproject/amp-wp/pull/2059. Props westonruter.

## I18N

* Improve I18N strings. See https://github.com/ampproject/amp-wp/pull/1866. Props swissspidy.
* Improve readability of non-ASCII characters in Schema.org metadata by using `JSON_UNESCAPED_UNICODE`. See https://github.com/ampproject/amp-wp/pull/1997. Props ziodave.
* Consolidate translator comments for forgotten URLs string. See https://github.com/ampproject/amp-wp/pull/1819. Props swissspidy.
* Remove changelog from readme to facilitate translation. See https://github.com/ampproject/amp-wp/pull/1872. Props swissspidy.
* Fix displaying commenter name when contains accented characters by using `JSON_UNESCAPED_UNICODE`. See https://github.com/ampproject/amp-wp/pull/1811. Props swissspidy.

## Misc Bugfixes

* Fix printing of PHP upgrade notice. See https://github.com/ampproject/amp-wp/pull/2071. Props westonruter.
* Fix stray semicolon in `AMP_Analytics_Options_Submenu`. See https://github.com/ampproject/amp-wp/pull/2037. Props swissspidy.
* Fix warning triggered when filtering Kses allowed attributes. See https://github.com/ampproject/amp-wp/pull/1976. Props fumikito.
* Fix invoking `is_amp_endpoint()` when there is no `WP_Query`. See https://github.com/ampproject/amp-wp/pull/1930. Props westonruter.

## Dependencies

* Configure Renovate, pin dependencies, and keep dependencies up to date. See https://github.com/ampproject/amp-wp/pull/1712, https://github.com/ampproject/amp-wp/pull/1752, https://github.com/ampproject/amp-wp/pull/1942, and [many others](https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Apr+milestone%3Av1.1+is%3Aclosed+author%3Arenovate-bot). Props renovate-bot.
* Update PHP-CSS-Parser to 8.3.0. See https://github.com/ampproject/amp-wp/pull/1842. Props westonruter.
* Switch to installing wp-dev-lib via composer instead of via submodule. See https://github.com/ampproject/amp-wp/pull/1131. Props westonruter, kasparsd, felixarntz.
* Update ESLint configuration. See https://github.com/ampproject/amp-wp/pull/1870. Props swissspidy.
* Update Webpack to v4, install webpack-cli. See https://github.com/ampproject/amp-wp/pull/1869. Props swissspidy.
* Bump minimum PHP version requirement to 5.4 and include FasterImage library dynamically. See https://github.com/ampproject/amp-wp/pull/1809. Props felixarntz, westonruter.
* Bump 'Tested up to' in readme.txt to WordPress 5.1. See https://github.com/ampproject/amp-wp/pull/1923. Props westonruter.
* Use version 2.1 of WPCS. See https://github.com/ampproject/amp-wp/pull/1868, https://github.com/ampproject/amp-wp/pull/2108. Props swissspidy.
* Add missing FasterImage and Stream vendor dependencies in builds. See https://github.com/ampproject/amp-wp/pull/1841. Props westonruter.
* Add PHP extension dependencies to `composer.json`. See https://github.com/ampproject/amp-wp/pull/1992. Props swissspidy.
* Run `npm audit fix`. See https://github.com/ampproject/amp-wp/pull/1892. Props swissspidy.
* Pin npm-run-all to 4.1.5. See https://github.com/ampproject/amp-wp/pull/1890. Props westonruter.

## AMP Spec Updates

* Update allowed tags/attributes from spec in amphtml 1903141753530. See https://github.com/ampproject/amp-wp/pull/2004. Props westonruter.
* Update allowed tags/attributes from spec in amphtml v1903070012530. See https://github.com/ampproject/amp-wp/pull/1951. Props westonruter.
* Update amphtml from v1902072121410 to v1902191749350. See https://github.com/ampproject/amp-wp/pull/1891. Props westonruter.
* Update AMP spec from v1811202257200 to v1902072121410. See https://github.com/ampproject/amp-wp/pull/1862. Props westonruter.
* Update amphtml to v1903262220080. See https://github.com/ampproject/amp-wp/pull/2041. Props westonruter.
* Update amphtml to v1904021746450, including experimental support for `amp-script`. See https://github.com/ampproject/amp-wp/pull/2129. Props westonruter.

## Props

Thanks to the code contributors to this release: 

[Alberto Medina](https://github.com/amedina/) (amedina),
[Alessandro Stoppato](https://github.com/alexrah/) (alexrah),
[Andrew Taylor](https://github.com/ataylorme/) (ataylorme),
[Daniel McClure](https://github.com/danielmcclure/) (danielmcclure),
[David Riccitelli](https://github.com/ziodave/) (ziodave),
[Felix Arntz](https://github.com/felixarntz/) (felixarntz),
[Miina Sikk](https://github.com/miina/) (miina),
[Mostafa](https://github.com/mostafaabd/) (mostafaabd),
[Pascal Birchler](https://github.com/swissspidy/) (swissspidy),
[Paul Schreiber](https://github.com/paulschreiber/) (paulschreiber),
[Ryan Kienstra](https://github.com/kienstra/) (kienstra),
[Sean Fisher](https://github.com/srtfisher/) (srtfisher),
[Takahashi Fumiki](https://github.com/fumikito/) (fumikito), and
[Weston Ruter](https://github.com/westonruter/) (westonruter).

Thanks as well to those who [reported issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av1.1) and those who tested beta versions during this release.

----

# How to Prepare Changelog

List all pull requests in a given milestone, excluding those which have the `changelogged` label: https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Apr+milestone%3Av1.1+is%3Aclosed+sort%3Acreated-asc+-label%3Achangelogged

Open the console and run this:

```js
copy( (function extractChangelog() {
    const rows = [];
    for ( const row of document.querySelectorAll( '.js-issue-row' ) ) {
        const itemLink = row.querySelector( '.link-gray-dark' );

        let entry = '* ';
        entry += itemLink.textContent;
        entry += '. ';

        entry += 'See ' + itemLink.href + '. ';
        entry += 'Props ' + row.querySelector( '[data-hovercard-type=user]' ).textContent + '.';
        rows.push( entry );
    }
    rows.reverse();
    return rows.join( "\n" );
})() )
```

Paste into a markdown document. For each pull request, open and determine if props should be given to anyone else.

Then mark the checkbox in the pull request list and move on to the next.

When done with the page, add the `changelogged` label to all PRs on the page, and move on to the next.
