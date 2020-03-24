This is the first release candidate pre-release for the v1.5. For the full list of changes in this release, please see the [1.5 milestone](https://github.com/ampproject/amp-wp/milestone/24?closed=1), with [77 closed issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+closed%3A%3C2020-03-24T06%3A00%3A00Z+is%3Aclosed+milestone%3Av1.5) and [99 merged pull requests](https://github.com/ampproject/amp-wp/issues?q=merged%3A%3C2020-03-24T06%3A00%3A00Z+is%3Amerged+milestone%3Av1.5+-author%3Arenovate-bot).

## Changelog

What follows are the key changes in this release, broken down into categories.

### Optimizer

* Implement [server-side rendering](https://blog.amp.dev/2019/08/07/faster-amp-on-the-origin-amp-ssr/) (SSR) of AMP pages, enabling generation of Optimized (aka Transformed) AMP pages. This includes a PHP port of the [AMP Optimizer](https://github.com/ampproject/amp-toolbox/tree/master/packages/optimizer). https://github.com/ampproject/amp-wp/issues/958, https://github.com/ampproject/amp-wp/pull/4019, https://github.com/ampproject/amp-wp/issues/4369, https://github.com/ampproject/amp-wp/pull/4371
* Remove duplicate script entries. https://github.com/ampproject/amp-wp/issues/3489, https://github.com/ampproject/amp-wp/pull/3732
* Remove scripts for components that were not detected in output buffer. https://github.com/ampproject/amp-wp/pull/3705
* Introduce `AmpProject` namespace. https://github.com/ampproject/amp-wp/issues/3810, https://github.com/ampproject/amp-wp/issues/4188, https://github.com/ampproject/amp-wp/pull/4364

### Transitional Mode and Paired Browsing

* Add paired browsing interface for Transitional mode to aid with checking parity. https://github.com/ampproject/amp-wp/issues/3365, https://github.com/ampproject/amp-wp/pull/3656, https://github.com/ampproject/amp-wp/issues/4127, https://github.com/ampproject/amp-wp/pull/4163, https://github.com/ampproject/amp-wp/pull/3863, https://github.com/ampproject/amp-wp/issues/3932, https://github.com/ampproject/amp-wp/pull/3963
* Allow opting-out of AMP-to-AMP links. https://github.com/ampproject/amp-wp/issues/3689, https://github.com/ampproject/amp-wp/pull/4146
* Prevent validation errors on valid `mailto:` links; restrict AMP-to-AMP linking to HTTP(S) protocol links. https://github.com/ampproject/amp-wp/issues/4182, https://github.com/ampproject/amp-wp/pull/4251

### CSS Handling

* Add stylesheet information to validated URL screen, eliminating the CSS manifest HTML comment preceding the `style[amp-custom]` element. https://github.com/ampproject/amp-wp/issues/2169, https://github.com/ampproject/amp-wp/pull/4026, https://github.com/ampproject/amp-wp/pull/4275, https://github.com/ampproject/amp-wp/pull/4283, https://github.com/ampproject/amp-wp/issues/4294, https://github.com/ampproject/amp-wp/pull/4411
* Show notice on frontend when there is excessive CSS. https://github.com/ampproject/amp-wp/issues/1801
* Detect high cache miss rate for obtaining parsed CSS from variable stylesheets; add ability to prevent storing parsed CSS in transients. https://github.com/ampproject/amp-wp/issues/2092, https://github.com/ampproject/amp-wp/pull/4177
* Improve handling of fetching external stylesheets; not enough information given when `fetch_external_stylesheet` failure happened. https://github.com/ampproject/amp-wp/issues/2449, https://github.com/ampproject/amp-wp/pull/4257
* Prioritize inline CSS for theme stylesheets. https://github.com/ampproject/amp-wp/pull/3877
* Preserve styles applied via `[style]` attribute selectors. https://github.com/ampproject/amp-wp/pull/4105
* Add patch from PHP-CSS-Parser to prevent malformed CSS properties leaking AMP validation error past the sanitizer. Fixes malformed CSS properties leak AMP validation error past the sanitizer. https://github.com/ampproject/amp-wp/issues/4113, https://github.com/ampproject/amp-wp/pull/4290
* Automatically extract `@viewport` CSS at-rules to meta viewport tag. https://github.com/ampproject/amp-wp/issues/4118, https://github.com/ampproject/amp-wp/pull/4375
* Semicolon at end of declaration block in media query produces invalid CSS; require unreleased version of PHP-CSS-Parser. https://github.com/ampproject/amp-wp/issues/4197, https://github.com/ampproject/amp-wp/pull/4300
* Use `Cache-Control` directive for external stylesheet caching. https://github.com/ampproject/amp-wp/issues/4293, https://github.com/ampproject/amp-wp/pull/4404
* Don't tree-shake allowed child classes of `amp-date-picker` if it's in the DOM. https://github.com/ampproject/amp-wp/issues/4334, https://github.com/ampproject/amp-wp/pull/4339
* Remove extraneous closing brace from `AMP_Core_Theme_Sanitizer::add_nav_menu_styles()`. Trailing right brace in tree-shaken CSS when using featured image in Twenty Twenty theme. https://github.com/ampproject/amp-wp/issues/4335, https://github.com/ampproject/amp-wp/pull/4370, https://github.com/ampproject/amp-wp/issues/4336
* Exclude processing style attributes inside of Mustache templates. https://github.com/ampproject/amp-wp/pull/4374

### Reader Mode

* Pass entire Reader mode templates through post-processor. https://github.com/ampproject/amp-wp/issues/2202, https://github.com/ampproject/amp-wp/pull/3781
* CSS in Reader mode is not minified. https://github.com/ampproject/amp-wp/issues/688
* build_post_featured_image() runs unnecessarily. https://github.com/ampproject/amp-wp/issues/732
* Redirect to non-AMP version when making non-singular AMP request. https://github.com/ampproject/amp-wp/pull/4184
* Avoid entering The Loop when rendering Reader template. https://github.com/ampproject/amp-wp/pull/4185
* Add core block stylesheets to Reader mode template. https://github.com/ampproject/amp-wp/issues/4204, https://github.com/ampproject/amp-wp/pull/4299
* Split Reader mode style template part stylesheet from action-supplied styles. https://github.com/ampproject/amp-wp/pull/4205
* Ensure AMP is not available for disabled posts in Reader mode. https://github.com/ampproject/amp-wp/pull/4209

### Parsing

* Prevent removal of closing `table` and `td` tags in `script[template="amp-mustache"]`. Fixes Mustache templates for tables using `script[type=text/plain]` are corrupted. https://github.com/ampproject/amp-wp/issues/4254, https://github.com/ampproject/amp-wp/pull/4333
* Support content after HTML end tag. Fixes failure to normalize documents with HTML comments after `</body>`. https://github.com/ampproject/amp-wp/issues/4282, https://github.com/ampproject/amp-wp/pull/4297
* Validation broken in Genesis themes by `Document::normalize_document_structure()`. https://github.com/ampproject/amp-wp/issues/4104
* Fix parsing of malformed `meta[charset]` tag. https://github.com/ampproject/amp-wp/issues/4179, https://github.com/ampproject/amp-wp/pull/4181
* Support WordPress installs without UTF-8 charset (by converting to UTF-8). https://github.com/ampproject/amp-wp/issues/855, https://github.com/ampproject/amp-wp/pull/3758, https://github.com/ampproject/amp-wp/pull/4296

### Sanitization and Validation

* Improve validating sanitizer with context for why element/attribute is invalid. https://github.com/ampproject/amp-wp/issues/1420, https://github.com/ampproject/amp-wp/pull/3780, https://github.com/ampproject/amp-wp/pull/4405
* Add support for `mandatory_oneof` and `mandatory_anyof` attribute constraints. https://github.com/ampproject/amp-wp/issues/938, https://github.com/ampproject/amp-wp/pull/4285
* Serve back JSON exclusively in `amp_validate` requests. This fixes validation requests to prevent the error: “URL validation failed to due to the absence of the expected JSON-containing `AMP_VALIDATION` comment after the body”. https://github.com/ampproject/amp-wp/issues/3887, https://github.com/ampproject/amp-wp/pull/3898, https://github.com/ampproject/amp-wp/pull/4045
* Add `AMP_DOM_Document` & meta tag sanitizer. https://github.com/ampproject/amp-wp/pull/3758, https://github.com/ampproject/amp-wp/pull/4107
* Validate height, width & layout attributes to prevent percentage units and bogus values being erroneously permitted for width/height attributes. https://github.com/ampproject/amp-wp/issues/2146, https://github.com/ampproject/amp-wp/pull/3728
* Fix invalid layout on non-AMP elements, where `height=100%` results in invalid `layout=fill` added.  https://github.com/ampproject/amp-wp/pull/4111
* The HTML4 `meta[http-equiv=Content-Type]` causes validation error to leak and should convert automatically to HTML5 `meta[charset]`. https://github.com/ampproject/amp-wp/issues/3469
* Show plugin name when listing incompatible plugins. https://github.com/ampproject/amp-wp/pull/3881
* Investigate validation errors that are not sanitized in WordPress.org themes. https://github.com/ampproject/amp-wp/issues/4060
* Add validation of individual properties in meta content attributes. https://github.com/ampproject/amp-wp/issues/4070, https://github.com/ampproject/amp-wp/pull/4137
* Prevent validation errors for URLs with leading or trailing spaces. https://github.com/ampproject/amp-wp/issues/4117, https://github.com/ampproject/amp-wp/pull/4166
* Add source information for script/style dependencies and inline scripts/styles. Fixes scripts and styles enqueued before wp_enqueue_scripts fail to get sources identified. Identify sources for inline scripts/styles.  Ensure core script/style dependencies get enqueueing theme/plugin as source. https://github.com/ampproject/amp-wp/issues/4133, https://github.com/ampproject/amp-wp/issues/4134, https://github.com/ampproject/amp-wp/pull/4135
* Add validation of JSON to prevent AMP validation errors. https://github.com/ampproject/amp-wp/issues/4320, https://github.com/ampproject/amp-wp/pull/4340, https://github.com/ampproject/amp-wp/issues/4430, https://github.com/ampproject/amp-wp/pull/4431
* Remove source stack comments from `script` and `style` elements prior to sanitization to prevent CSS parse errors and validation errors from occurring. https://github.com/ampproject/amp-wp/issues/4420, https://github.com/ampproject/amp-wp/pull/4428

### Conversion

* Prevent `decoding=async` from being copied from `img` to `amp-img` since invalid (and built-in); raise validation error for `loading!=lazy`. https://github.com/ampproject/amp-wp/issues/3938, https://github.com/ampproject/amp-wp/pull/3940
* Prevent `loading=lazy` from being copied from `iframe` to `amp-iframe` since invalid (and built-in). https://github.com/ampproject/amp-wp/issues/3939, https://github.com/ampproject/amp-wp/pull/3941
* Handle sanitization of `security`, `marginwidth` & `marginheight` attributes when converting `iframe` to `amp-iframe`. https://github.com/ampproject/amp-wp/issues/3950, https://github.com/ampproject/amp-wp/pull/3954
* Automatically convert `head[profile]` to `head > link[rel=profile]`. https://github.com/ampproject/amp-wp/issues/4131, https://github.com/ampproject/amp-wp/pull/4193
* Conditionally remove `html[xmlns]`, convert `html[xml:lang]` to `html[lang]`. https://github.com/ampproject/amp-wp/issues/4132, https://github.com/ampproject/amp-wp/pull/4194
* Improve conversion of `resizable` iframes and those containing `placeholder` & `overflow`. https://github.com/ampproject/amp-wp/issues/4288, https://github.com/ampproject/amp-wp/pull/4292

### Embeds

* Provide a placeholder element for Twitter embeds. https://github.com/ampproject/amp-wp/pull/1753
* Improve handling of YouTube embeds. https://github.com/ampproject/amp-wp/issues/3313, https://github.com/ampproject/amp-wp/pull/3358
* Enable captions on Gallery shortcodes. https://github.com/ampproject/amp-wp/issues/3658, https://github.com/ampproject/amp-wp/pull/3659, https://github.com/ampproject/amp-wp/pull/4009
* For a Gallery block with a lightbox, allow viewing multiple images in the lightbox. https://github.com/ampproject/amp-wp/pull/3823
* Twitter embed in Classic Block is duplicated; prevent `wpautop()` from modifying Twitter embed. https://github.com/ampproject/amp-wp/issues/3865, https://github.com/ampproject/amp-wp/pull/3874
* Remove handling of Jetpack shortcodes. https://github.com/ampproject/amp-wp/issues/3309, https://github.com/ampproject/amp-wp/pull/3678
* For a Gallery block with a lightbox, allow viewing multiple images in the lightbox. https://github.com/ampproject/amp-wp/issues/2849, https://github.com/ampproject/amp-wp/pull/3823
* Add initial support for embedding TikTok videos. https://github.com/ampproject/amp-wp/issues/4326, https://github.com/ampproject/amp-wp/pull/4357
* Fix `amp-facebook` being wrapped in a `<p>` tag when it should be in post root like `amp-twitter`. https://github.com/ampproject/amp-wp/pull/4384,

### Block Editor

* Add an 'AMP Preview' button to the block editor. https://github.com/ampproject/amp-wp/issues/2934, https://github.com/ampproject/amp-wp/pull/3323, https://github.com/ampproject/amp-wp/pull/3392, https://github.com/ampproject/amp-wp/issues/4368, https://github.com/ampproject/amp-wp/pull/4397
* Improve displaying validation errors' invalid markup in Gutenberg block warning notice. https://github.com/ampproject/amp-wp/issues/3664, https://github.com/ampproject/amp-wp/pull/4401
* Copy Change for "Remove Element" Button. https://github.com/ampproject/amp-wp/issues/3822, https://github.com/ampproject/amp-wp/pull/4398

### AMP Spec Updates

* Update allowed tags/attributes from spec in amphtml 2003031842100. Newly supported components include `amp-inline-gallery`, `amp-mega-menu`, `amp-nested-menu` and more. https://github.com/ampproject/amp-wp/pull/4390
* Stop pinning amp-carousel at v0.1 so that v0.2 can be used. https://github.com/ampproject/amp-wp/issues/3700, https://github.com/ampproject/amp-wp/pull/3115

### Stories Editor

* Remove AMP Stories and eliminate the obsolete experiences UI. https://github.com/ampproject/amp-wp/issues/4203, https://github.com/ampproject/amp-wp/pull/4315

### Other

* Add AMP support for protected posts. https://github.com/ampproject/amp-wp/issues/3428, https://github.com/ampproject/amp-wp/pull/3697
* Integrate with Site Health. https://github.com/ampproject/amp-wp/pull/3886, https://github.com/ampproject/amp-wp/issues/2199
* Prevent failed attempts to override the `reply-title` heading in comment form. https://github.com/ampproject/amp-wp/issues/2489, https://github.com/ampproject/amp-wp/pull/4388
* Eliminate post-processor cache. https://github.com/ampproject/amp-wp/issues/4178, https://github.com/ampproject/amp-wp/pull/4391
* Add PHP static analysis via PHPStan. https://github.com/ampproject/amp-wp/issues/4342, https://github.com/ampproject/amp-wp/pull/4373, https://github.com/ampproject/amp-wp/pull/4378
* Fix doubled image margins in Twenty Twenty. https://github.com/ampproject/amp-wp/issues/4419, https://github.com/ampproject/amp-wp/pull/4421
* Fix sizing and positioning of custom logo in Twenty Twenty. https://github.com/ampproject/amp-wp/issues/4418, https://github.com/ampproject/amp-wp/pull/4422

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera), [Alberto Medina](https://github.com/amedina), [Artem Russakovskii](https://github.com/archon810), [Hendrawan Kuncoro ](https://github.com/pentatonicfunk), [Hernán Villanueva](https://github.com/chvillanuevap), [Jer Clarke](https://github.com/jerclarke), [John Ritterbush](https://github.com/jritterbush), [Jonathan Barnett](https://github.com/indieisaconcept), [Kasper Myram](https://github.com/kmyram), [Lofesa](https://github.com/Lofesa), [Maciej Mackowiak](https://github.com/maciejmackowiak), [Pascal Birchler](https://github.com/swissspidy), [Paul Schreiber](https://github.com/paulschreiber), [Pierre Gordon](https://github.com/pierlon), [Ryan Kienstra](https://github.com/kienstra), [Ryan Smith](https://github.com/rsmith4321), [Thierry Muller](https://github.com/ThierryA), [Thomas McMahon](https://github.com/TwisterMc), [spasibych](https://github.com/spasibych), and [Weston Ruter](https://github.com/westonruter).

## Installation

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [1.5.0-RC1-built](https://github.com/ampproject/amp-wp/releases/tag/1.5.0-RC1-built).-->
