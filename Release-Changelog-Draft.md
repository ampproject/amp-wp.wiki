# 2.1

Some key features in this release include:

* **Customizable Paired URL Structures**: For paired AMP sites (using Reader or Transitional template modes) you can finally customize the paired AMP URLs, including using `/amp/`, `?amp=1`, `?amp`, or even a completely custom URL scheme.   
* **Redesigned AMP Validation in Block Editor:** Validation errors in the block editor are now much less obtrusive as they now appear in a sidebar in the block editor. Additionally, validation now happens asynchronously which greatly speeds up saving with DevTools enabled.
* **Hero Image Prerendering:** Hero images (like custom logo, header image, and featured image) are identified on the page and they will now get prerendered (skipping lazy-loading) to ensure they do not negatively impact the Largest Contentful Paint (LCP) metric in Core Web Vitals (CWV).
* **Serving AMP scripts as ES modules to modern browsers:** To reduce the amount of JavaScript that is served to visitors, modern browsers will now be served `module` scripts.

For the full list of changes in this release, please see the [2.1 milestone](https://github.com/ampproject/amp-wp/milestone/28?closed=1), with [55 closed issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av2.1) and [98 merged pull requests](https://github.com/ampproject/amp-wp/pulls?q=milestone%3Av2.1+is%3Amerged+-label%3Adependencies) (minus dependency updates).

Read on for the full details.

## Changelog

### Routing

* **Customizable Paired URL Structures**: One of the most frequent requests we've received over the years is to have more control over the structure of paired AMP URLs. (Remember that paired URLs only apply to Transitional/Reader template modes since Standard template mode is AMP-first in that the canonical URLs themselves are AMP.) Historically, the `/amp/` URL endpoint was limited to single post URLs in Reader mode for the legacy post templates, whereas the `?amp` query param was used for pages and all URLs in Transitional mode and any AMP page using a Reader theme. These restrictions have been lifted, so now you can use any paired URL structure you like regardless of whether you're in Transitional or Reader mode and irrespective of the template being viewed. By default the `?amp=1` query param is used as the paired URL structure for new installs, but you can also use the `/amp/` endpoint suffix for all paired URLs. You can even implement a totally custom structure, such as a subdomain or using a path prefix. When switching from `/amp/` to `?amp=1`, redirects will prevent 404s. (https://github.com/ampproject/amp-wp/issues/2204, https://github.com/ampproject/amp-wp/pull/5558, https://github.com/ampproject/amp-wp/pull/4312, https://github.com/ampproject/amp-wp/issues/5861, https://github.com/ampproject/amp-wp/pull/5862, https://github.com/ampproject/amp-wp/issues/2062, https://github.com/ampproject/amp-wp/issues/3357, #4442, #5804)

![image](https://user-images.githubusercontent.com/134745/100795935-b6ecfd00-33d4-11eb-9876-f49ef7bab045.png)

* **Improved support for late-defined AMP slugs.** If you happen to change the AMP slug (query var) from the default `amp` to something else like `lite`, you can do so either via the `amp_query_var` filter or via the (deprecated) `AMP_QUERY_VAR` constant. In early versions of the AMP plugin, this customization was commonly done in the theme. However, this happens much too late for the AMP plugin to be able to switch to a Reader theme or now to properly route paired AMP requests. Instead of limiting the user to the AMP Legacy theme and the `?amp=1` paired URL structure, when the query var is defined late it is now cached in an option so that it can be made available early in WordPress's execution (at `plugins_loaded`). Since such late-defined slugs are still not ideal, a new Site Health check will recommend that you move it from the theme to a plugin. (https://github.com/ampproject/amp-wp/pull/6125, #5789, #5859)

### Validation and Developer Tools

* **Visual refresh of validation screens.** The way to represent “unreviewed” validation errors has changed. Instead of being styled like unmoderated comments with an orange background, they now appear with bolded text and a white background. In contrast, reviewed errors get a gray background and unbolded text. In this way, they are styled similarly to unread/read messages in an email client. When the invalid markup causing a validation error is kept, then the error gets a red left border. This new design language is carried throughout all the validation screens as well as the new AMP Validation sidebar in the block editor. (https://github.com/ampproject/amp-wp/issues/5995, https://github.com/ampproject/amp-wp/pull/6067)
* Fix incorrect title for admin bar menu item when dev tools is disabled and on an AMP page. #6124, #6126

![Updated design for validation errors on validated URL screen](https://user-images.githubusercontent.com/3411173/116415934-bd9a6780-a7ee-11eb-9b59-5bede410dead.png)

* **Copying Validation Errors to Clipboard:** When on the Validated URL screen, you can now copy to the clipboard the full JSON data for a validation error or all validation errors for a URL. This should greatly facilitate getting support. (https://github.com/ampproject/amp-wp/issues/5209, https://github.com/ampproject/amp-wp/pull/5500, https://github.com/ampproject/amp-wp/issues/5825, https://github.com/ampproject/amp-wp/pull/5835)
* Show error when attempting to validate an AMP-unavailable URL instead of forcing AMP to be available. (#5295, #5296)
* Asynchronously populate counts for unreviewed validation errors and validated URLs in admin menu and dashboard widget. (#5772, #5900, #6120, #6122)
* Optimize method of stripping validation response of affixed HTML comments. (#6011, #6021)
* Prevent paired browsing client script from being sanitized. (#6099)
* Avoid failing validation requests when response is redirect. (#6069)
* Use WP Cron to periodically check site URLs for AMP validation, but move behind feature flag filter until Site Scanning is implemented. (#1756, #5515, #5228, #5892)
* URL validation CLI script contains logic that should be made available outside the CLI script. (#5307, #5306)

### Editor

* **Redesigned AMP Validation in Block Editor:** Checking for validation issues is no longer performed synchronously during post updates, greatly speeding up the save process. When AMP validation errors are reported in the editor, previously they were displayed as inline warning notices with each block which had an AMP validation error. This was obtrusive and it could break the layout of nested blocks. These inline warnings have been eliminated in favor of showing all the validation information in an AMP Validation sidebar in the editor. A block toolbar button indicates when there is an error and provides a shortcut to open the sidebar. The validation errors in the sidebar provide much more information than the inline notices previously did, including the theme/plugin responsible for the error. (https://github.com/ampproject/amp-wp/issues/3821, https://github.com/ampproject/amp-wp/pull/5589, #3673, https://github.com/ampproject/amp-wp/pull/5929, https://github.com/ampproject/amp-wp/issues/2069, https://github.com/ampproject/amp-wp/pull/5741, #5304, #5887, #5870)

Before | After
-------|------
![Validation errors in block editor before](https://user-images.githubusercontent.com/134745/117373753-ba534b80-ae80-11eb-833a-4dc22a85ac7b.png) | ![Validation errors in block editor after](https://user-images.githubusercontent.com/134745/117373756-bb847880-ae80-11eb-8a6f-d952bc71d2bc.png)

* **Introduce AMP status panel to document sidebar and pre-publish checks.**  To improve visibility of AMP validation issues in the block editor when developer tools are enabled, the “Enable AMP” toggle has been moved to a new AMP panel in the document sidebar. This panel now includes the validation status message and a button to take you to the AMP Validation sidebar. This same panel is also now presented in the pre-publish checks. (https://github.com/ampproject/amp-wp/issues/5997, https://github.com/ampproject/amp-wp/pull/6027, https://github.com/ampproject/amp-wp/pull/6022)

Before | After
-------|-----
![post-sidebar-before](https://user-images.githubusercontent.com/134745/117375582-23888e00-ae84-11eb-80b6-077def63cc82.png) | ![post-sidebar-after](https://user-images.githubusercontent.com/134745/117375584-24b9bb00-ae84-11eb-8707-be994838fd7b.png)

* Eliminate AMP validation from Classic Editor. (#5996)
* Make parameters to Gutenberg filter callbacks more robust to prevent possible JS error when media library is being filtered. (#5866)

### Optimizer

* **Hero Image Prerendering**: To reduce the Largest Contentful Paint ([LCP](https://web.dev/lcp/)) metric, the AMP Optimizer now prerenders hero image(s). It will automatically identify heroes from images in the header (including custom logo and header image) as well as the featured image and first content image. When the automatic hero image determination doesn't get it right, you can supply a `data-hero-candidate` attribute to inform the Optimizer which images should also be identified as heroes for prerendering. Note that currently only the first two images with `data-hero-candidate` will be prerendered (but see https://github.com/ampproject/amp-toolbox-php/issues/55#issuecomment-818090508). If you supply the `data-hero` attribute on any image, then the Optimizer will disregard any images that have been marked with `data-hero-candidate`. (https://github.com/ampproject/amp-wp/issues/5055, https://github.com/ampproject/amp-wp/pull/5350, https://github.com/ampproject/amp-wp/issues/5824, https://github.com/ampproject/amp-wp/issues/5923, https://github.com/ampproject/amp-wp/pull/5934, https://github.com/ampproject/amp-wp/pull/6168, https://github.com/ampproject/amp-wp/pull/6062, https://github.com/ampproject/amp-wp/issues/6061, https://github.com/ampproject/amp-toolbox-php/pull/141, https://github.com/ampproject/amp-toolbox-php/pull/149, https://github.com/ampproject/amp-toolbox-php/pull/144, https://github.com/ampproject/amp-toolbox-php/pull/141, https://github.com/ampproject/amp-toolbox-php/pull/136, https://github.com/ampproject/amp-toolbox-php/pull/135, https://github.com/ampproject/amp-toolbox-php/pull/115, #6111, #5823)
* **Serve AMP scripts as ES modules to modern browsers.** The `RewriteAmpUrls` optimizer transformer was [ported](https://github.com/ampproject/amp-toolbox-php/pull/119) to [amp-toolbox-php](https://github.com/ampproject/amp-toolbox-php/). This transformer rewrites AMP `script` tags to use `type=module` for supporting browsers. These scripts are comprised of ES modules which reduce the overall amount of code since polyfills for older browsers are omitted. Support for older browsers remains by serving the original AMP scripts with `nomodule`. This transformer also allows opting-in to the LTS versions of AMP scripts (cf. https://github.com/ampproject/amp-wp/issues/4600). Additional changes will facilitate script [self-hosting](https://github.com/ampproject/amp-wp/issues/5581) in a future release. (https://github.com/ampproject/amp-wp/pull/6037, https://github.com/ampproject/amp-toolbox-php/pull/140, https://github.com/ampproject/amp-toolbox-php/pull/130, https://github.com/ampproject/amp-toolbox-php/pull/122)
* **Optimization of `amp-bind`.** A new transformer has been added to the Optimizer which improves performance of `amp-bind` by making it faster to locate the elements that have bound attributes when server-side rendering is enabled (as it is by default). (https://github.com/ampproject/amp-wp/pull/6117, https://github.com/ampproject/amp-toolbox-php/issues/84, https://github.com/ampproject/amp-toolbox-php/pull/162, #6117)
* The Optimizer has been split out into a separate [amp-toolbox-php](https://github.com/ampproject/amp-toolbox-php/) package which is now a dependency for the plugin. (#4567, #5582)
* Refactor Optimizer integration to make use of the injector. (#6064, #6065, #6121)
* Improve string rendition of float numbers for sizers. (#5494)

### Reader Mode

* **Editor theme support styling from primary theme now applies to Reader templates.** If you added blocks that used any colors from the primary theme's palette (defined in the `editor-color-palette` theme support), these predefined colors would be entirely absent when you viewed an AMP page in Reader mode—both for AMP Legacy templates and Reader themes. Styles were likewise missing for gradient presets (`editor-gradient-presets`) and font sizes (`editor-font-sizes`). This has now been fixed. All styles for these theme support features are now dynamically generated in PHP for inclusion on AMP pages. On the AMP Legacy templates, where the primary theme context is present, the theme support features are pulled straight from `get_theme_support()`. When a Reader theme is active, however, the primary active theme's support features are not registered in memory; in this case, the active theme's support features are stored in an option so that they can then be available when the plugin switches to another theme for serving AMP pages in Reader mode. (https://github.com/ampproject/amp-wp/issues/5229, https://github.com/ampproject/amp-wp/pull/6042)
* Prevent infinite recursion error when active theme is set to be same as reader theme; ensure generator meta tag indicates reader mode when transitional mode applied. (#5093, #5899)

### Embeds

* **Support for PDF embeds in File block.** In Gutenberg 10.5, the File block now supports embedding PDFs (see https://github.com/WordPress/gutenberg/pull/30857). When such a File block appears on an AMP page, its `object[type=application/pdf]` element will be automatically converted into an [`amp-google-document-embed`](https://amp.dev/documentation/components/amp-google-document-embed/?format=websites) element. (https://github.com/ampproject/amp-wp/issues/6083, https://github.com/ampproject/amp-wp/pull/6112)
* Fix support for Instagram Reel permalinks. (https://github.com/ampproject/amp-wp/issues/6169, https://github.com/ampproject/amp-wp/pull/6170)
* Improve handling of Tumblr embeds by preventing validation errors and a failure to embed. (#4757, #5926)
* Remove apparently obsolete polldaddy subdomain oEmbed test. (#5654)

### CSS and Styling

* **Inherit `object-fit` and `object-position` styles.** In the past when your theme used `object-fit`/`object-position` style properties on images and videos they would not show up on AMP pages when the `img` and `video` elements were converted into `amp-img` and `amp-video` respectively. This required having to add additional AMP-specific styling. This is no longer the case as the `img` and `video` elements that AMP creates inside of `amp-img` and `amp-video` now have default styling to `inherit` these style properties. This also applies to the `noscript` fallback images/videos. Special support for core themes and the Cover block were able to be removed, and cases in other themes/plugins should now more often work out of the box. The overall CSS is also reduced. (https://github.com/ampproject/amp-wp/pull/5955, https://github.com/ampproject/amp-wp/issues/6028)
* Eliminate obsolete transformation of `@-moz-document url-prefix()` Firefox CSS hack into `@supports (-moz-appearance:meterbar)`. (#5801, #5998)
* Escape instances of `</style>` as `<\/style>` in parsed (external) stylesheets. (#5937)
* Make dark mode selector more specific to override light mode CSS properties in Twenty Twenty-One theme. (#5975, #5977)

### CLI

* **Add `wp amp optimizer` WP-CLI command.** _(Experimental)_ The AMP Optimizer from [amp-toolbox-php](https://github.com/ampproject/amp-toolbox-php/) is bundled with the AMP plugin and its CLI interface is now accessible via WP-CLI. New commands include `wp amp optimizer optimize`, `wp amp optimizer transformer list`, and `wp amp optimizer transformer config`. See [pull request](https://github.com/ampproject/amp-wp/pull/6063) for details. (https://github.com/ampproject/amp-wp/issues/6053, https://github.com/ampproject/amp-wp/pull/6063, https://github.com/ampproject/amp-wp/issues/6064, https://github.com/ampproject/amp-wp/pull/6065, https://github.com/ampproject/amp-toolbox-php/pull/150, https://github.com/ampproject/amp-toolbox-php/pull/92, https://github.com/ampproject/amp-toolbox-php/pull/139, #6116)
* Add reference site export & import commands. (#5162)

### Settings Screen

* Improve discoverability of “Save Changes” button on AMP settings screen. (#5353, #5443)
* Display SUMMARY marker by preventing inline display. (#6118)

### Sanitization and Conversion

* Disable tap delay by reducing meta viewport to just `width=device-width`. (#5894, #5903)
* Add `rel="nofollow noreferrer noopener"` to amp-wp.org link in form submission message. (#6076, #6082)

### Infrastructure and Testing

* **QA Tester Plugin:** A new [QA Tester Plugin](https://github.com/ampproject/amp-wp/wiki/Development-Builds#-qa-tester) is available which can be installed to greatly facilitate switching between prereleases and builds for unmerged pull requests. (https://github.com/ampproject/amp-wp/issues/4767, https://github.com/ampproject/amp-wp/pull/4770)
* Add support for Composer v2. (#5568)
* Limit linting and fixing to files changed with develop. (#4402, #4441)
* Switch from Renovate to Dependabot for dependency updates. (#4831)
* Run tests via GitHub Actions. (#5201)
* Fix warnings that occur during PHP testing with coverage. (#5224)
* Add Webpack plugin to ignore JS and PHP asset files when stylesheet used as entrypoint. (#6078)
* Replace Codecov bash uploader with GHA counterpart. (#6074)
* Add functional tests for CLI commands. (#3076, #6070)
* Handle CSS build process with Webpack. (#6057)
* Use latest WP image for local env; create database during env setup. (#5980)
* Increase default Jest timeout to 30s. (#5901)
* Optimize GHA runtime. (#5888)
* Run ESLint on PR fork without generating report. (#5876)
* Local env: Ensure default database is created for WP to be installed. (#5974)
* Only run PHPStan (on all PHP files) in pre-commit hook if there is a modified PHP file. (#5747, #5424, #5438)
* Add phpcs checks with WordPress-VIP-Go ruleset. (#5742)
* Fix warnings from @wordpress/no-global-event-listener ESLint rule. (#5731, #5732)
* Remove obsolete NPM dev dependencies. (#5636, #5669)
* Improve diff output for PHP files. (#5694)
* Set php and js coverage threshold to 0.1%. (#5670)
* Add /vendor to testPathIgnorePatterns for JS unit tests. (#5584)
* Update CI status badge in readme. (#5583)
* Helper function assertSimilarMarkup() strips attributes instead of normalizing them. (#5420)
* WP CLI not bootstrapped in PHPUnit environment. (#5523, #5524)
* Add theme-unit-test reference site. (#5493)
* Update Codecov configuration. (#5341)
* Ignore docs folder when code coverage is being processed. (#5334)

### Documentation

* Eliminate readme.txt in favor of just readme.md. (#5791, #5807, #5815)
* Compress banner images and logo images with Squoosh. (#6179)
* Update docs generation. (#5968)
* Update GitHub issue/PR templates. (#5806)

### Removed/Deprecated

* **Deprecated/removed rarely-used AMP-specific settings:** The block editor included various settings that controlled some low-level details of AMP, including whether an image got the `noloading` attribute or what AMP `layout` should be applied for a given block. These were just confusing for users and were not helpful, especially since they didn't apply to the non-AMP version of the page (which will no longer necessarily be the case with [Bento AMP](https://blog.amp.dev/2021/01/28/bento/)). For this reason, those settings as well as fit-text and AMP-specific blocks have been deprecated or removed. These features make more sense in ecosystem plugins; for example instead of an `amp-mathml` block, users should rather use the AMP-compatible [MathML Block](https://wordpress.org/plugins/mathml-block/) plugin. Not all AMP-specific settings have been removed, for example the carousels or lightboxes on galleries, but they'll be revisited at a later date. Users of the editor should not need to know anything about AMP and they needn't see "AMP" mentioned anywhere unless they want those technical details. (https://github.com/ampproject/amp-wp/issues/4554, https://github.com/ampproject/amp-wp/issues/4555, https://github.com/ampproject/amp-wp/issues/4556, https://github.com/ampproject/amp-wp/pull/5575, https://github.com/ampproject/amp-wp/pull/5573, https://github.com/ampproject/amp-wp/pull/5574, #4557, #5729)
* Deprecate obsolete `amp_post_template_add_analytics_script()`. (#5722)
* Remove unused images. (#5978)
* Eliminate redundant legacy method of adding Schema.org metadata. (#5663)

### Compatibility

* Ensure PHP 8 compatibility of plugin. (#5480, #5475)
* Fix polyfill dependency issues on WP 4.9. (#6100, #6119)

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

Adam Silverstein (@adamsilverstein), Alain Schlesser (@schlessera), Alberto A. Medina (@amedina), Artem Russakovskii (@archon810), @dikeii, eD! Thomas (@edequalsawesome), @hasanbahtiar, Ikem (@inaikem), Jason (@jauyong), John Watkins (@johnwatkins0), Joshua Wold (@jwold), Junior Miranda (@juniormiranda89), Kasper Myram (@kmyram), Kristofer Baxter (@kristoferbaxter), @maciejmackowiak, @MackenzieHartung, Marco Ferrari (@marco-msg-ferrari), @martn234, Mike Kormendy (@mkormendy), Milind More (@milindmore22), @ospira, Pascal Birchler (@swissspidy), Pierre Gordon (@pierlon), Piotr Delawski (@delawski), Pradeep Sonawane (@pradeep910), Raja Anbazhagan (@raja-anbazhagan), @ravau, Ryan Kienstra (@kienstra), Sebastian Benz (@sebastianbenz), Weston Ruter (@westonruter)

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.1.0-built](https://github.com/ampproject/amp-wp/releases/tag/2.1.0-built).-->
