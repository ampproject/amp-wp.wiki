# 2.2

...

## Changelog

* Integrate **AMP-compatible directory** of themes and plugins, highlighting the ecosystem components that are known to work well. (#2313, #6597, #6725, #6726, #6681, #6704, #6723)
* Add **Site Scanner** to check key templates for AMP compatibility issues with plugins themes. Results inform recommendations for the template mode, plugin suppression, and trying alternative AMP-compatible themes/plugins. Site Scanning is exposed on Settings screen and Onboarding Wizard. (#4719, #6610, #6650, #6740, #6742, #6741, #6791, #6615, #6692, #6683, #6691, #6705, #6760, #6777, #6743, #6698, #6696, #6690, #6689)
* Add **Support screen** that facilitates users to submit site information privately with a submission UUID to reference in a support topic. This eliminates the need for the Google Form we were previously using. (#5939, #6147, #6627, #6604, #6652, #6764, #6707, #6718)
* Introduce support for a more flexible AMP via **Bento** with dynamic levels of sandboxing enforcement. (#6443, #6546, #6769, #5549, #6715, #6787, #6788, #6767, #6577, #6757)
* Remove plugin-specific data at plugin **uninstallation**. A new toggle on the settings screen allows uninstall without AMP data removal. (#3210, #6422, #6486, #6632)

### Settings Screen and Onboarding Wizard

* Reduce size of UI elements on Settings screen. (#5559, #6500)
* Update Settings page to include "Other" section including user-specific DevTools toggle. (#6501, #5578)
* Add Site Review to final step of Onboarding Wizard to allow users to browse around key AMP-enabled URLs to verify it is working as expected. Also add a Review section to the Settings screen. (#6071, #6596)

### Site Health

* Add Site Health test for page caching (advanced cache) and recommend if not detected. (#4386, #6456)
* Prompt user to flush page cache when changing template mode or reader theme (and page caching is detected). (#4843, #6467)
* Detect available object caching backend(s) to guide users toward persistent object caching plugins. (#5780, #6493)

### Embeds

* Persist YouTube URL parameters when converting to `amp-youtube`, including the seek time. (#4518, #6423)
* Add overflow buttons to Twitter, Facebook, and Instagram embeds. This is necessary since the Bento components no longer cause layout shifts if they need to resize. (#6502)
* Update `amp-twitter` to use `fixed-height` layout with a default height matching minimal tweet height. (#6504, #6510)

### CSS

* Mark `amp-story-captions` as element containing dynamic content. (#6628)
* Provide ability to bypass conversion of inline style attributes and `!important` qualifiers via new `transform_important_qualifiers` argument to style sanitizer. (#6295, #6589)
* Fix prioritization of TT1 stylesheet after core theme sanitizer changes. (#6625)
* Prevent completely tree-shaken styles from triggering excessive CSS. (#6624)

### Validation

* Discontinue doing synchronous validation requests upon activating plugins; instead, do Site Scanning in an admin notice upon activating a plugin. (#5101, #6685, #6758)
* Re-validate site URLs used for Site Scanning in weekly scheduled task. (#5750, #6520)
* Add validation error source attribution for script translations and `wp_editor()` (#4750, #6670, #6668)
* Add garbage collection for stale and redundant validation data. (#4779, #6763)
* Track assets those registered or enqueued in block's render callback to prevent erroneous attribution. (#6579, #5411, #6231)
* Update amphtml spec to 2111242025000. (#6651, #6697, #6712, #6752)
* Ignore WordPress core as a source when there is a theme/plugin error source in block editor AMP sidebar. Errors emitted by `core/shortcode` will no longer be blamed on WordPress core. (#6667, #6675)
* Eliminate static emoji handling since most browsers now support natively. (#6717)
* Improve displaying of unreviewed counts for Validated URLs and Validation Errors to reduce the loading flash with each page load. (#6765, #6770)
* Fix selection of Reader theme causing validated URLs to always be stale. (#6779)
* Mark scripts output by `wp_comment_form_unfiltered_html_nonce()` and `wp_post_preview_js()` as being in AMP Dev Mode so they are not sanitized; they only appear when logged-in and they are don't negatively impact PX. (#6680)

### Conversion

* Add opt-in support for custom non-AMP scripts, where keeping a non-AMP script disables CSS tree-shaking and disables various conversions which could break the included scripts. Provide mechanism to prevent `noscript` unwrapping, and disables unwrapping whenever custom non-AMP scripts are kept. (#6030, #6528)
* Add support for native `img`. This involves a `native_img_used` argument on the image sanitizer which is disabled by default, but it will be enabled by default in the next release (since native `img` will be valid AMP). It is enabled when in the loose sandboxing level. (#6518)
* Add opt-in to prevent `POST` forms from being converted to `amp-form` (with `action-xhr`). This opt-in is enabled when in loose or moderate sandboxing levels. (#6527)
* Add Bento opt-in via `amp_bento_enabled` filter. (#6353, #6537)
* Introduce Bento sanitizer to handle with `bento`-prefixed components. (#6722)
* Propagate width/height styles as width/height attributes when setting layout. (#6662)
* Use intrinsic as default layout for video instead of responsive layout. (#6761)
* Fix height of Video blocks when native `video` is used. (#6762)

### WP Core Compatibility

* Fix backwards compatibility with older versions of WP by fixing polyfills, gracefully degrading, and omitting certain features. (#6773, #6775, #6789, #6776, #6782)
* Mark wp-polyfill as an AMP Dev Mode script for Paired Browsing. (#6721)
* Implement WP 5.9 change to remove empty query string when removing endpoint from a URL that contains a URL fragment. (#6727)
* Fix test in WP 5.9-beta1: Cast term IDs to integers instead of using `sanitize_key()`. (#6754)

### Tech debt

* Fix default arg and actual arg key mismatch in comment sanitizer. (#4624)
* Use class constants instead of classes as string literals. (#6545)
* Remove obsolete `include_layout_in_wp_kses_allowed_html`. (#6572)
* Remove obsolete (and unused) `SavePostValidationEvent`. (#6771)

### Performance

* Avoid fetching image dimensions over HTTP when images are on the filesystem. (#5115, #6448)
* Improve page experience for fonts in core themes with `preload` links and `font-display`. (#6036, #6674)

### Routing & Mobile Redirection

* Eliminate `amphtml` AMP-to-AMP linking attribute from links to fix broken structure data. (#6599, #6661)
* Add robots noindexing to PWA service worker install page. (#6669)

### Dependencies

* Update amp-toolbox-php from 0.6.0 to to 0.8.3. (#6498, #6551, #6567, #6568, #6657, #6768, #6792)

### Infrastructure & Testing

* Ensure services that are delayed and have requirements are scheduled correctly. (#6548, #6529)
* Allow for required GHA job statuses to be reported so that all PR checks have a status. (#6378, #6393)
* Make E2E environment setup more robust; add GHA reporter for E2E and JS unit tests. (#6280)
* Trigger CI jobs when a dependency file is modified. (#6400)
* Add GitHub action to auto-merge Dependabot pull requests and combine Gutenberg dependency updates in a single PR. (#6298, #6302, #6347, #6380, #6401, #6478, #6349, #6379, #6439)
* Change time dependabot creates PRs. (#6482)
* Add CODEOWNERS. (#6296)
* Fix phpstan v0.12.99 static analysis failures. (#6600)
* Update phpstan config for 1.0.0. (#6673)
* Remove empty scripts after webpack compilation. (#6778, #6780)
* Add LGTM code analysis. (#6587, #6608)
* Add CodeQL GHA to find potential security vulnerabilities. (#6591)
* Ensure only a single instance of a workflow using the same concurrency group will run at a time. (#6592)
* Fix and modernize E2E tests. (#6613, #6620, #6747, #6751)
* Update svgo Babel config. (#6562)
* Migrate QA plugin to separate repo. (#6427)
* Convert issue templates into issue forms. (#6543)










----

## Props (Old)

Alain Schlesser (@schlessera), Alberto Medina (@amedina), @arthur791004, Dhaval Parekh (@dhaval-parekh), Joshua Wold (@jwold), @ktmn, Milind More (@milindmore22), Pascal Birchler (@swissspidy), Pierre Gordon (@pierlon), Piotr Delawski (@delawski), Roland Farkas (@rolandfarkasCOM), Thrijith Thankachan (@thrijith), Weston Ruter (@westonruter)

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.1.4-built](https://github.com/ampproject/amp-wp/releases/tag/2.1.4-built).-->



----

# Generated by GitHub

## What's Changed
* Bad usage of `tax_query` param deletes a lot more than it should by @aidvu in https://github.com/ampproject/amp-wp/pull/4488
* Only use LIBXML_HTML_NODEFDTD is available by @schlessera in https://github.com/ampproject/amp-wp/pull/4486
* Safeguard metadata configuration value against bad filters by @schlessera in https://github.com/ampproject/amp-wp/pull/4487
* Update dependency browserslist to v4.11.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4472
* Update dependency babel-jest to v25.2.4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4451
* Update dependency eslint-plugin-import to v2.20.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4467
* Update dependency autoprefixer to v9.7.5 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4429
* Update dependency react to v16.13.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4409
* Fix failing tests by @pierlon in https://github.com/ampproject/amp-wp/pull/4507
* Only move meta tags to the head when required and add processing for meta[http-equiv] by @pierlon in https://github.com/ampproject/amp-wp/pull/4505
* Cast i-amphtml-intrinsic-sizer dimensions to integers to prevent AMP validation errors by @westonruter in https://github.com/ampproject/amp-wp/pull/4506
* Raise default threshold for disabling CSS caching by @schlessera in https://github.com/ampproject/amp-wp/pull/4513
* Update selected featured image ID on select by @pierlon in https://github.com/ampproject/amp-wp/pull/4453
* Account for more YouTube URL formats by @kienstra in https://github.com/ampproject/amp-wp/pull/4508
* Fix processing of element child sanitization loop when invalid elements are replaced with children by @westonruter in https://github.com/ampproject/amp-wp/pull/4512
* Update hostname used for WordPress TV embeds to fix external HTTP requests by @westonruter in https://github.com/ampproject/amp-wp/pull/4524
* Add CSS monitoring time series to Site Health debugging info by @schlessera in https://github.com/ampproject/amp-wp/pull/4519
* Fix securing multi-line mustache templates by @westonruter in https://github.com/ampproject/amp-wp/pull/4521
* Cache response status and headers when fetching external stylesheets by @pierlon in https://github.com/ampproject/amp-wp/pull/4509
* Update Optimizer test specs by @pierlon in https://github.com/ampproject/amp-wp/pull/4527
* Force status code of validation responses to be 200 by @westonruter in https://github.com/ampproject/amp-wp/pull/4533
* Add requirements to plugin file header by @schlessera in https://github.com/ampproject/amp-wp/pull/4543
* Update dependency autoprefixer to v9.7.6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4539
* Update dependency css-loader to v3.5.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4537
* Update dependency babel-jest to v25.2.6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4510
* Ensure that validation query vars persist through redirects by @westonruter in https://github.com/ampproject/amp-wp/pull/4544
* Use title case for Paired Browsing link in edit post screen by @westonruter in https://github.com/ampproject/amp-wp/pull/4540
* Mock all embed tests and rename embed class files by @pierlon in https://github.com/ampproject/amp-wp/pull/4474
* Prevent styles from being removed when in Customizer preview with Standard mode by @pierlon in https://github.com/ampproject/amp-wp/pull/4553
* Restore unification of multi-page post content in Reader mode by @westonruter in https://github.com/ampproject/amp-wp/pull/4547
* Add button into Site Health to reenable CSS transient caching by @schlessera in https://github.com/ampproject/amp-wp/pull/4522
* Fix unit tests by @pierlon in https://github.com/ampproject/amp-wp/pull/4564
* Add new accessibility sanitizer by @schlessera in https://github.com/ampproject/amp-wp/pull/4535
* Restrict doing plugin upgrade routine when not in admin by @westonruter in https://github.com/ampproject/amp-wp/pull/4538
* Update tests after block-library/style.css changes in Gutenberg 7.9 by @westonruter in https://github.com/ampproject/amp-wp/pull/4579
* Stub request based on test scenario by @pierlon in https://github.com/ampproject/amp-wp/pull/4588
* Fix handling of Mustache templates by @kienstra in https://github.com/ampproject/amp-wp/pull/4583
* Update contributing docs by @westonruter in https://github.com/ampproject/amp-wp/pull/4581
* Elevate all known options into AmpProject\AmpWP\Option interface by @schlessera in https://github.com/ampproject/amp-wp/pull/4545
* Refactor conditional checks in is_amp_endpoint() and improve guidance when _doing_it_wrong() by @hansschuijff in https://github.com/ampproject/amp-wp/pull/4574
* For the 'Preview AMP' button, replace tooltip with title attribute by @kienstra in https://github.com/ampproject/amp-wp/pull/4601
* Update dependency core-js to v3.6.5 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4558
* Update dependency babel-jest to v25.3.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4550
* Bump https-proxy-agent from 2.2.2 to 2.2.4 by @dependabot in https://github.com/ampproject/amp-wp/pull/4596
* Update pull request template based on new workflow by @westonruter in https://github.com/ampproject/amp-wp/pull/4592
* Fix parsing of class names like 'w-1/3' as used in selectors like '.w-1\/3' by @westonruter in https://github.com/ampproject/amp-wp/pull/4610
* Update allowed tags/attributes from spec in amphtml 2004142326360 by @westonruter in https://github.com/ampproject/amp-wp/pull/4548
* Expose fatal errors that occur while validating a URL by @westonruter in https://github.com/ampproject/amp-wp/pull/4542
* Ensure other plugins won't interfere with validated URLs' post_row_actions or meta boxes by @schlessera in https://github.com/ampproject/amp-wp/pull/4534
* Tweak optimizer for consistency by @schlessera in https://github.com/ampproject/amp-wp/pull/4614
* Add README.md file by @schlessera in https://github.com/ampproject/amp-wp/pull/4613
* Update dependency babel-jest to v25.4.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4605
* Update dependency browserslist to v4.12.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4611
* Sanitize widgets during post-processing by @pierlon in https://github.com/ampproject/amp-wp/pull/4515
* Prevent distortion of images with a 'sizes' attribute by @pierlon in https://github.com/ampproject/amp-wp/pull/4622
* Fix failing tests by @pierlon in https://github.com/ampproject/amp-wp/pull/4642
* Update WordPress packages by @swissspidy in https://github.com/ampproject/amp-wp/pull/4408
* Update dependency postcss to v7.0.28 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4645
* Update dependency css-loader to v3.5.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4546
* Catch validation errors for implicit layout missing width and height by @schlessera in https://github.com/ampproject/amp-wp/pull/4541
* Prevent ACK state of non-modified validation errors from being lost; update validation error icons by @pierlon in https://github.com/ampproject/amp-wp/pull/4382
* Update dependency @wordpress/block-editor to v3.10.0 by @pierlon in https://github.com/ampproject/amp-wp/pull/4660
* Add input file configuration parsing for spec tests by @schlessera in https://github.com/ampproject/amp-wp/pull/4662
* Update dependency @wordpress/babel-preset-default to v4.12.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4494
* Update dependency xwp/wp-dev-lib to v1.6.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4630
* Enable SSR by default, remove use of WP_DEBUG as a signal. by @adamsilverstein in https://github.com/ampproject/amp-wp/pull/4669
* Fix post preview in Reader mode by @westonruter in https://github.com/ampproject/amp-wp/pull/4665
* Adapt heights, sizes and media attributes for SSR by @schlessera in https://github.com/ampproject/amp-wp/pull/4482
* Update dependency xwp/wp-dev-lib to v1.6.4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4681
* Strip leading BOM+whitespace and trailing HTML comment before parsing validation response JSON by @westonruter in https://github.com/ampproject/amp-wp/pull/4679
* Strip multiple BOM characters by @westonruter in https://github.com/ampproject/amp-wp/pull/4683
* Update dependency eslint to v7 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4677
* Use amp-embedly-card for Tiktok embeds by @pierlon in https://github.com/ampproject/amp-wp/pull/4682
* Pin amp-experiment to v0.1 by @pierlon in https://github.com/ampproject/amp-wp/pull/4690
* Suppress Site Health ICU test if site or home URL is not an IDN by @pierlon in https://github.com/ampproject/amp-wp/pull/4698
* Update dependency wp-coding-standards/wpcs to v2.3.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4721
* Update dependency uuid to v7.0.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4490
* Update dependency babel-jest to v26 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4652
* Update dependency moment to v2.25.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4639
* Update dependency postcss to v7.0.30 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4649
* Update dependency eslint-plugin-react to v7.20.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4691
* Update dependency terser-webpack-plugin to v2.3.6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4627
* Update dependency eslint-plugin-jest to v23.11.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4648
* Update dependency webpack to v4.43.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4615
* Update dependency uuid to v8 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4637
* Raise PHPStan level to 4 in lib/common by @schlessera in https://github.com/ampproject/amp-wp/pull/4686
* Update dependency @wordpress/plugins to v2.16.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4501
* Update dependency @wordpress/url to v2.15.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4727
* Update dependency @wordpress/jest-puppeteer-axe to v1.8.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4585
* Update dependency @wordpress/e2e-test-utils to v4.7.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4498
* Update dependency @wordpress/scripts to v9.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4726
* Raise PHPStan level to 4 in lib/optimizer by @schlessera in https://github.com/ampproject/amp-wp/pull/4685
* Update dependency eslint-plugin-jest to v23.13.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4736
* Raise PHPStan level to 3 for AmpProject\AmpWP by @schlessera in https://github.com/ampproject/amp-wp/pull/4732
* Update dependency autoprefixer to v9.8.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4737
* Update dependency eslint-plugin-jest to v23.13.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4739
* Always download latest version of PHPStan by @schlessera in https://github.com/ampproject/amp-wp/pull/4738
* Update allowed tags/attributes from spec in amphtml to 2005050322002 by @westonruter in https://github.com/ampproject/amp-wp/pull/4701
* Suppress display of fatal errors during validate request by @pierlon in https://github.com/ampproject/amp-wp/pull/4746
* Expose `amp_enabled` as an attribute in the REST API and always protect the postmeta counterpart by @pierlon in https://github.com/ampproject/amp-wp/pull/4689
* Make CollectionPage the default Schema.org type for archive queries by @westonruter in https://github.com/ampproject/amp-wp/pull/4680
* Update dependency uuid to v8.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4749
* Update dependency moment to v2.26.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4748
* Update dependency @wordpress/babel-preset-default to v4.13.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4724
* Update dependency @babel/core to v7.9.6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4636
* Update dependency @wordpress/data to v4.18.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4496
* Update dependency @wordpress/components to v9.6.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4463
* Update dependency @wordpress/blocks to v6.16.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4462
* Scaffolding for new onboarding wizard by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4741
* Use responsive layout for blocks with alignwide class by @deepaklalwani97 in https://github.com/ampproject/amp-wp/pull/4693
* Update dependency @wordpress/block-editor to v3.11.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4725
* Update dependency eslint to v7.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4760
* Omit non-standard type attribute during <amp-iframe> normalization by @itowhid06 in https://github.com/ampproject/amp-wp/pull/4759
* Remove duplicated HTML_GET_HEAD_OPENING_TAG_PATTERN in comment by @westonruter in https://github.com/ampproject/amp-wp/pull/4762
* Revert "Update pull request template based on new workflow" by @pierlon in https://github.com/ampproject/amp-wp/pull/4794
* Fix failing Optimizer spec tests with ID generation by @schlessera in https://github.com/ampproject/amp-wp/pull/4799
* Setup wizard: Container UI and fetching/updating of options by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4765
* Update dependency eslint to v7.2.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4814
* Bump websocket-extensions from 0.1.3 to 0.1.4 by @dependabot in https://github.com/ampproject/amp-wp/pull/4818
* Update amphtml validator spec to v2005150002001 by @westonruter in https://github.com/ampproject/amp-wp/pull/4817
* Update dependency eslint-plugin-import to v2.21.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4820
* Update dependency eslint-plugin-import to v2.21.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4821
* Remove the `wp-has-aspect-ratio` class from block embeds by @pierlon in https://github.com/ampproject/amp-wp/pull/4813
* Make amp_get_current_url() more robust by @westonruter in https://github.com/ampproject/amp-wp/pull/4807
* Add locking code to develop branch as preparation by @schlessera in https://github.com/ampproject/amp-wp/pull/4826
* Add release-zip job and workflow by @schlessera in https://github.com/ampproject/amp-wp/pull/4769
* Update dependency eslint-plugin-import to v2.21.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4829
* Split dev and prod builds into two different jobs by @schlessera in https://github.com/ampproject/amp-wp/pull/4832
* Update dependency eslint-plugin-jest to v23.13.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4778
* Update dependency source-map-loader to v1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4773
* Update dependency @babel/cli to v7.10.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4776
* Update dependency @babel/plugin-proposal-class-properties to v7.10.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4781
* Update dependency postcss to v7.0.32 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4772
* Update dependency terser-webpack-plugin to v2.3.7 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4808
* Update dependency @babel/polyfill to v7.10.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4782
* Update dependency @wordpress/hooks to v2.8.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4584
* Update dependency @wordpress/plugins to v2.17.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4791
* Update dependency @wordpress/data to v4.19.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4788
* Update dependency @wordpress/block-editor to v4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4792
* Update dependency @wordpress/compose to v3.16.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4495
* Update dependency @wordpress/components to v9.7.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4787
* Update dependency @wordpress/blocks to v6.17.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4786
* Update dependency @wordpress/edit-post to v3.18.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4464
* Update dependency @wordpress/api-fetch to v3.16.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4806
* Run build GHA workflow for all release branches by @pierlon in https://github.com/ampproject/amp-wp/pull/4834
* Update references to build script by @westonruter in https://github.com/ampproject/amp-wp/pull/4836
* Update dependency @wordpress/babel-preset-default to v4.14.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4785
* Update dependency eslint-plugin-eslint-comments to v3.2.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4771
* Update dependency @babel/core to v7.10.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4777
* Update dependency @wordpress/eslint-plugin to v6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4728
* Add REST endpoint for AMP options by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4828
* Update dependency @wordpress/e2e-test-utils to v4.8.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4789
* Update dependency @wordpress/i18n to v3.13.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4790
* Setup wizard: Reader theme screen by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4800
* Use commit SHA from recently pushed commit by @pierlon in https://github.com/ampproject/amp-wp/pull/4839
* Add Optimizer conceptual diagram to README.md file by @schlessera in https://github.com/ampproject/amp-wp/pull/4840
* Update dependency css-loader to v3.6.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4842
* Add paragraph about serverside rendering to README by @schlessera in https://github.com/ampproject/amp-wp/pull/4841
* Rename PHPCS and PHPUnit config files by @westonruter in https://github.com/ampproject/amp-wp/pull/4844
* Update dependency @wordpress/babel-preset-default to v4.15.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4845
* Update dependency @wordpress/compose to v3.17.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4846
* Update dependency @wordpress/data to v4.20.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4847
* Update dependency @wordpress/blocks to v6.18.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4849
* Update dependency @wordpress/plugins to v2.18.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4855
* Update dependency @wordpress/url to v2.16.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4856
* Update dependency @wordpress/api-fetch to v3.17.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4850
* Setup wizard: Global style updates by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4837
* Setup wizard: Add error boundary to catch errors throughout the app by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4859
* Prevent printing styles for Site Health on every admin page by @pierlon in https://github.com/ampproject/amp-wp/pull/4861
* Prevent output of schema.org meta script if empty array by @pierlon in https://github.com/ampproject/amp-wp/pull/4860
* Base64-encode Sizer SVG files by @schlessera in https://github.com/ampproject/amp-wp/pull/4862
* Fix merging of viewport at-rules nested in other rules by @westonruter in https://github.com/ampproject/amp-wp/pull/4866
* Replace deprecated PHPStan autoload_files option by @schlessera in https://github.com/ampproject/amp-wp/pull/4867
* Revert decimal image size hotfix by @schlessera in https://github.com/ampproject/amp-wp/pull/4864
* Prevent building zips for PR if it's from a forked repository by @pierlon in https://github.com/ampproject/amp-wp/pull/4873
* Remove deprecated PHPStan autoload_files option by @schlessera in https://github.com/ampproject/amp-wp/pull/4868
* Add dependency injector by @schlessera in https://github.com/ampproject/amp-wp/pull/4877
* Update dependency moment to v2.27.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4884
* Add ability to suppress plugins from AMP responses by @westonruter in https://github.com/ampproject/amp-wp/pull/4657
* Eliminate majority of references to ~master~ branch by @westonruter in https://github.com/ampproject/amp-wp/pull/4887
* Eliminate long-deprecated AMP_Blacklist_Sanitizer by @westonruter in https://github.com/ampproject/amp-wp/pull/4888
* Update amphtml to v2006112352000 by @westonruter in https://github.com/ampproject/amp-wp/pull/4892
* Fix PluginSuppression tests in PHP 7.4 by @westonruter in https://github.com/ampproject/amp-wp/pull/4889
* Update dependency autoprefixer to v9.8.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4893
* Update dependency @babel/cli to v7.10.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4890
* Setup wizard: technical background screen by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4833
* Update dependency eslint-plugin-jest to v23.14.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4895
* Update dependency eslint to v7.3.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4885
* Update dependency autoprefixer to v9.8.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4896
* Update dependency eslint-plugin-jest to v23.16.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4897
* Add PHP 8 as a build job on Travis; bump some jobs up to PHP 7.4 by @pierlon in https://github.com/ampproject/amp-wp/pull/4894
* Update dependency terser-webpack-plugin to v3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4809
* Update dependency @wordpress/eslint-plugin to v7 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4848
* Update dependency @babel/core to v7.10.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4891
* Update dependency @wordpress/block-editor to v4.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4851
* Update dependency webpack-cli to v3.3.12 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4880
* Update dependency @wordpress/edit-post to v3.19.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4854
* Update dependency @wordpress/e2e-test-utils to v4.9.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4853
* Update dependency @wordpress/components to v9.8.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4852
* Register services with the service container immediately after loading by @schlessera in https://github.com/ampproject/amp-wp/pull/4907
* Update outdated npm packages by @pierlon in https://github.com/ampproject/amp-wp/pull/4908
* Update dependency babel-jest to v26.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4905
* Use latest Gutenberg version for tests by @pierlon in https://github.com/ampproject/amp-wp/pull/4901
* Update dependency uuid to v8.2.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4911
* Update dependency eslint-plugin-jsdoc to v28.5.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4910
* Install latest version of PWA plugin from WordPress.org by @westonruter in https://github.com/ampproject/amp-wp/pull/4912
* Update dependency autoprefixer to v9.8.4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4904
* Update dependency eslint-plugin-jest to v23.17.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4903
* Update dependency eslint to v7.3.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4902
* Setup wizard: Mode selection screen  by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4900
* Validate filtered services by @schlessera in https://github.com/ampproject/amp-wp/pull/4915
* Disable service container filtering by default by @schlessera in https://github.com/ampproject/amp-wp/pull/4916
* Use SVG variant of `yes-alt` Dashicon by @pierlon in https://github.com/ampproject/amp-wp/pull/4942
* Setup wizard: summary screens by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4909
* Update dependency sirbrillig/phpcs-variable-analysis to v2.8.2 by @pierlon in https://github.com/ampproject/amp-wp/pull/4947
* Set status for HTTPS status Site Health test to critical if `is_ssl()` returns false by @pierlon in https://github.com/ampproject/amp-wp/pull/4948
* Update dependency eslint-plugin-import to v2.22.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4949
* Implement support for mobile redirection by @pierlon in https://github.com/ampproject/amp-wp/pull/4796
* Setup wizard: Add welcome screen by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4943
* Update dependency eslint-plugin-react to v7.20.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4951
* Setup wizard reader themes: indicate which themes can't be installed by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4945
* Update dependency eslint-plugin-react to v7.20.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4953
* Update dependency source-map-loader to v1.0.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4964
* Onboarding wizard UI polish by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4966
* Add plugin activation notice by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4963
* Turn off Developer Tools when user preference is disabled by @westonruter in https://github.com/ampproject/amp-wp/pull/4955
* Setup wizard: Done screen by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4954
* Ensure save screen has all option data by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4973
* Prevent sanitization of Customizer preview styles by @pierlon in https://github.com/ampproject/amp-wp/pull/4977
* Update dependency eslint to v7.4.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4983
* Update dependency grunt to v1.2.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4982
* Update wizard UI and improve e2e tests by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4980
* Optimize AMP_Tag_And_Attribute_Sanitizer::get_missing_mandatory_attributes() by @schlessera in https://github.com/ampproject/amp-wp/pull/4991
* Allow mobile redirection in dev mode and allow mobile switcher link in Customizer preview (if in Transitional mode) by @westonruter in https://github.com/ampproject/amp-wp/pull/4987
* Improve AMP admin bar item when DevTools is turned on or off by @westonruter in https://github.com/ampproject/amp-wp/pull/4986
* Add Settings link to the AMP admin bar item when Dev Tools enabled by @westonruter in https://github.com/ampproject/amp-wp/pull/4993
* Add checking for whether AMP query var is defined too late for Reader themes by @westonruter in https://github.com/ampproject/amp-wp/pull/4999
* Update dependency eslint-plugin-jsdoc to v29 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5001
* Correctly show error count for unreviewed, removed & kept errors in Error Index by @pierlon in https://github.com/ampproject/amp-wp/pull/5000
* Implement ReaderThemeLoader service to load selected Reader theme for AMP pages by @westonruter in https://github.com/ampproject/amp-wp/pull/4984
* Suppress plugins early when making a Reader theme request by @westonruter in https://github.com/ampproject/amp-wp/pull/5009
* Update dependency eslint-plugin-jsdoc to v29.1.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5011
* Update dependency eslint-plugin-jsdoc to v29.1.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5012
* Settings screen updates by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/4998
* Remove escaping of title in legacy post templates by @westonruter in https://github.com/ampproject/amp-wp/pull/5026
* Ensure Customizer options presented are relevant for each Reader theme by @pierlon in https://github.com/ampproject/amp-wp/pull/5019
* Update dependency sirbrillig/phpcs-variable-analysis to v2.8.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5027
* Update dependency dealerdirect/phpcodesniffer-composer-installer to v0.7.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4944
* Harden ReaderThemesTest when custom theme directories present by @westonruter in https://github.com/ampproject/amp-wp/pull/5028
* Update dependency autoprefixer to v9.8.5 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5025
* Update dependency grunt-wp-deploy to v2.1.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5030
* Update dependency eslint-plugin-jsdoc to v29.1.4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5029
* Fix phpunit tests in WP 5.5 by @westonruter in https://github.com/ampproject/amp-wp/pull/5032
* Include theme versions in determining whether a validated URL is stale by @westonruter in https://github.com/ampproject/amp-wp/pull/5031
* Update npm dependencies by @pierlon in https://github.com/ampproject/amp-wp/pull/5022
* Update dependency eslint-plugin-jsdoc to v29.2.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5034
* Update dependency eslint-plugin-jest to v23.18.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4988
* Update dependency eslint-plugin-react to v7.20.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4967
* Update dependency eslint-plugin-react-hooks to v4.0.8 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4956
* Update dependency @wordpress/scripts to v12.1.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5036
* Onboarding wizard: fix persistence of previously selected template mode when user revisits wizard by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5033
* Update dependency @wordpress/plugins to v2.20.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4936
* Update dependency @wordpress/components to v10.0.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5035
* Update AMP Customizer with info option notices on controls, notice on Menus panel, and update AMP panel description by @westonruter in https://github.com/ampproject/amp-wp/pull/5037
* Revamp notice appearing in AMP Enabled toggle, revamp how plugin determines whether AMP can be disabled by @westonruter in https://github.com/ampproject/amp-wp/pull/5010
* Initialize plugin_configured as true if plugin options are not empty by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5042
* Update onboarding wizard entry points by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5038
* Plugin settings: Handle plugin suppression section with REST/React components by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5040
* Add server-timing abstraction by @schlessera in https://github.com/ampproject/amp-wp/pull/5005
* Bump lodash from 4.17.15 to 4.17.19 by @dependabot in https://github.com/ampproject/amp-wp/pull/5052
* Fix PHPStan false positives by @schlessera in https://github.com/ampproject/amp-wp/pull/5054
* Supported post types/templates setting: move to React/REST by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5044
* Lock PHPStan into stable releases again and remove unneeded ignores by @schlessera in https://github.com/ampproject/amp-wp/pull/5057
* Update dependency terser-webpack-plugin to v3.0.7 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5056
* Make settings screen 4.9 compatible by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5058
* Minor settings screen UI updates by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5049
* Fix height of "Serve all templates" toggle by @pierlon in https://github.com/ampproject/amp-wp/pull/5059
* Decouple supported post types from whether all templates are supported by @westonruter in https://github.com/ampproject/amp-wp/pull/5053
* Allow non-core themes to be installed if added by amp_reader_themes filter by @westonruter in https://github.com/ampproject/amp-wp/pull/5060
* Require user to be able to manage_options to obtain verbose Server-Timing by @westonruter in https://github.com/ampproject/amp-wp/pull/5061
* Bump plugin version to v2.0 by @pierlon in https://github.com/ampproject/amp-wp/pull/5062
* Update dependency eslint to v7.5.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5063
* Update dependency eslint-plugin-jsdoc to v30 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5064
* Update dependency eslint-plugin-jsdoc to v30.0.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5065
* Update dependency @wordpress/plugins to v2.20.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5069
* Update dependency @wordpress/components to v10.0.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5068
* Update dependency @wordpress/compose to v3.19.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4924
* Remove the Hulu & Vine embed handlers by @pierlon in https://github.com/ampproject/amp-wp/pull/5073
* Update amphtml validator spec to commit 3aa007a (spec file rev 1060) by @westonruter in https://github.com/ampproject/amp-wp/pull/5075
* Improve presentation of selected AMP Reader theme in themes list by @westonruter in https://github.com/ampproject/amp-wp/pull/5076
* Update PHP-CSS-Parser library by @pierlon in https://github.com/ampproject/amp-wp/pull/5081
* Allow using child theme of selected Reader theme as active theme by @westonruter in https://github.com/ampproject/amp-wp/pull/5080
* Compress reader mode theme screenshots by @pierlon in https://github.com/ampproject/amp-wp/pull/5071
* Add custom PHPCS ruleset by @schlessera in https://github.com/ampproject/amp-wp/pull/5085
* Modify comments link to go to non-AMP version of post when in legacy Reader mode by @pierlon in https://github.com/ampproject/amp-wp/pull/5088
* Rework how and whether galleries are rendered as carousels by @westonruter in https://github.com/ampproject/amp-wp/pull/4775
* Fix TikTok test by @pierlon in https://github.com/ampproject/amp-wp/pull/5094
* Update dependency webpack to v4.44.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5091
* Update dependency eslint-plugin-jest to v23.18.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5096
* Update dependency eslint-plugin-jest to v23.18.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5103
* Update dependency terser-webpack-plugin to v3.0.8 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5108
* Keep non-AMP Customizer link referencing the currently-previewed URL by @westonruter in https://github.com/ampproject/amp-wp/pull/5107
* Eliminate obsolete re-validation when switching template modes by @westonruter in https://github.com/ampproject/amp-wp/pull/5100
* Update dependency eslint-plugin-jest to v23.19.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5113
* Update dependency uuid to v8.3.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5112
* Update dependency @wordpress/plugins to v2.20.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5111
* Update dependency @wordpress/compose to v3.19.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5110
* Disable CSS tree shaking and CSS limit in Customizer preview by @westonruter in https://github.com/ampproject/amp-wp/pull/5105
* Ensure emoji AMP attribute can be restored if non-space whitespace used between attributes by @westonruter in https://github.com/ampproject/amp-wp/pull/5098
* Settings screen and wizard: template mode and reader themes design updates by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5067
* Supply newly-missing ImageObject type for publisher logo in Schema.org metadata by @westonruter in https://github.com/ampproject/amp-wp/pull/5121
* Add missing context element for XPath when processing video shortcodes text widgets by @westonruter in https://github.com/ampproject/amp-wp/pull/5074
* Restore noscript head elements immediately after parsing rather than at serialization by @westonruter in https://github.com/ampproject/amp-wp/pull/5097
* Minor onboarding/settings UI tweaks by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5092
* Update onboarding wizard stepper design elements by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5128
* Add REST preloading for settings screen and wizard by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5118
* General copy refinement by @amedina in https://github.com/ampproject/amp-wp/pull/5125
* Refine copy of Onboarding Wizard and Settings Screen by @amedina in https://github.com/ampproject/amp-wp/pull/5116
* Dynamically add the "Theme Selection" page if Reader mode is selected by @pierlon in https://github.com/ampproject/amp-wp/pull/5123
* Update dependency eslint-plugin-jest to v23.20.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5131
* Update dependency babel-jest to v26.2.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5130
* Update dependency webpack to v4.44.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5129
* Update dependency autoprefixer to v9.8.6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5134
* Update dependency eslint-plugin-jsdoc to v30.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5135
* Update dependency babel-jest to v26.2.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5138
* Add ability to copy theme mods from active theme to reader theme in AMP Customizer by @westonruter in https://github.com/ampproject/amp-wp/pull/5041
* Wizard/settings: set reader theme to null if the selected option is uninstallable by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5139
* Allow any active plugin to be suppressed by @westonruter in https://github.com/ampproject/amp-wp/pull/5133
* Prevent printing the request-filesystem-credentials-form in the head by @westonruter in https://github.com/ampproject/amp-wp/pull/5142
* Make sure submit_button() function exists before calling fs_connect() in ReaderThemes::can_install_theme() by @westonruter in https://github.com/ampproject/amp-wp/pull/5143
* Update dependency eslint to v7.6.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5141
* Prevent scoping total error index count in admin menu by @pierlon in https://github.com/ampproject/amp-wp/pull/5144
* Update copy in last step of onboarding flow by @amedina in https://github.com/ampproject/amp-wp/pull/5149
* Close output buffer in addition to cleaning after calling fs_connect by @westonruter in https://github.com/ampproject/amp-wp/pull/5151
* Update dependency terser-webpack-plugin to v3.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5154
* Allow boolean attributes to repeat repeat attribute name as attribute value by @westonruter in https://github.com/ampproject/amp-wp/pull/5157
* Improve styling of Plugin Suppression table by @westonruter in https://github.com/ampproject/amp-wp/pull/5158
* Update dependency eslint-plugin-jsdoc to v30.2.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5161
* Update dependency @wordpress/components to v10.0.4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5109
* Update dependency eslint-plugin-react to v7.20.5 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5106
* Add garbage collection of stylesheet information from URLs validated over a week ago by @westonruter in https://github.com/ampproject/amp-wp/pull/5150
* Move amp_is_enabled filter to amp_bootstrap_plugin() by @westonruter in https://github.com/ampproject/amp-wp/pull/5153
* Add Analytics option to settings screen by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5155
* Settings screen: switch to legacy if selected reader theme is active site theme by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5170
* Improve handling of polyfilled assets (and improve handling of Reader themes data) by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5164
* Rename is_amp_available() as amp_is_available() by @westonruter in https://github.com/ampproject/amp-wp/pull/5195
* Indicate reviewed status when viewing an individual validation error by @westonruter in https://github.com/ampproject/amp-wp/pull/5196
* Prevent finishing initialization if not on frontend by @delawski in https://github.com/ampproject/amp-wp/pull/5197
* Fallback to AMP Legacy Reader theme if active Reader theme is unavailable by @pierlon in https://github.com/ampproject/amp-wp/pull/5159
* Use UI font for mobile version switcher link by @westonruter in https://github.com/ampproject/amp-wp/pull/5194
* Ensure paired browsing template_include filter overrides other filters by @westonruter in https://github.com/ampproject/amp-wp/pull/5198
* Improve font sizes in onboarding wizard and settings screen by @westonruter in https://github.com/ampproject/amp-wp/pull/5192
* Add analytics vendor type checking; rewrite docs in details by @westonruter in https://github.com/ampproject/amp-wp/pull/5199
* Update dependency @wordpress/components to v10.0.5 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5208
* Update dependency babel-jest to v26.3.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5207
* Update dependency mini-css-extract-plugin to v0.10.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5210
* Improve amp-analytics guidance when googleanalytics is selected by @westonruter in https://github.com/ampproject/amp-wp/pull/5200
* Make homepage, description, and name all optional fields for Reader themes by @westonruter in https://github.com/ampproject/amp-wp/pull/5212
* Update dependency @wordpress/data to v4.22.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5178
* Wizard: move close button to the top in mobile view by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5211
* Abort AMP post-processing if an expected template actions are not triggered by @westonruter in https://github.com/ampproject/amp-wp/pull/5202
* Ensure non-AMP link in paired browsing does not redirect to AMP version by @westonruter in https://github.com/ampproject/amp-wp/pull/5214
* Defer mobile redirection to end of template_redirect action by @westonruter in https://github.com/ampproject/amp-wp/pull/5203
* Amend amp_get_current_url() to return null if the home URL cannot be parsed in CLI environment by @pierlon in https://github.com/ampproject/amp-wp/pull/5219
* Eliminate regex used to determine if content from output buffer is a valid HTML document since done actions now used by @pierlon in https://github.com/ampproject/amp-wp/pull/5217
* Update dependency eslint-plugin-react to v7.20.6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5223
* Update dependency lodash to v4.17.20 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5227
* Update dependency eslint-plugin-jsdoc to v30.2.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5226
* Tag internal PHP API surface and create index of what is publicly exposed by @westonruter in https://github.com/ampproject/amp-wp/pull/5218
* Fix typos in deprecation comments by @schlessera in https://github.com/ampproject/amp-wp/pull/5231
* Add link to analytics options in submenu and make all settings sections linkable by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5216
* Reduce top/bottom padding in wizard nav bar by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5235
* Add extra "AMP" header for themes to indicate their support for AMP by @westonruter in https://github.com/ampproject/amp-wp/pull/5230
* Update dependency eslint to v7.7.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5236
* Filter `sslverify` value when performing validation loopback request by @pierlon in https://github.com/ampproject/amp-wp/pull/5237
* Update dependency rtlcss to v2.6.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5238
* Update dependency eslint-plugin-jsdoc to v30.2.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5239
* Fix warnings that occur during PHP testing with coverage by @pierlon in https://github.com/ampproject/amp-wp/pull/5224
* Replace focus selector with a common class selector when used in a descendant combinator by @pierlon in https://github.com/ampproject/amp-wp/pull/5248
* Only show fatal errors on Validated URL screen when WP_DEBUG_DISPLAY is enabled by @pierlon in https://github.com/ampproject/amp-wp/pull/5243
* Add missing @internal tag to function in bootstrap file by @schlessera in https://github.com/ampproject/amp-wp/pull/5259
* Update dependency eslint-plugin-jsdoc to v30.2.4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5242
* Update dependency source-map-loader to v1.0.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5247
* Update dependency eslint-plugin-react-hooks to v4.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5241
* Annotate AnalyticsOptionsSubmenu class as internal by @schlessera in https://github.com/ampproject/amp-wp/pull/5260
* Add missing internal tags on deprecated code by @schlessera in https://github.com/ampproject/amp-wp/pull/5261
* Update link to analytics documentation by @pierlon in https://github.com/ampproject/amp-wp/pull/5262
* Fix layout of mobile version switcher in core themes by @pierlon in https://github.com/ampproject/amp-wp/pull/5255
* Remove checkbox column from error index since bulk actions removed by @westonruter in https://github.com/ampproject/amp-wp/pull/5266
* Reverse style traversal when turning sizes attribute into CSS by @schlessera in https://github.com/ampproject/amp-wp/pull/5263
* Legacy Customizer: Remove AMP toggle bind to mobile preview; default to tablet preview by @pierlon in https://github.com/ampproject/amp-wp/pull/5258
* Fix validation of amp-bodymovin-animation loop attribute by @westonruter in https://github.com/ampproject/amp-wp/pull/5267
* Remove unused REMOVED_SOURCES constant by @schlessera in https://github.com/ampproject/amp-wp/pull/5269
* Prevent wp_print_service_workers() from happening at wp_print_footer_scripts in legacy Reader mode by @westonruter in https://github.com/ampproject/amp-wp/pull/5270
* Settings screen: allow showing success notice multiple times by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5265
* Update dependency eslint-plugin-jsdoc to v30.3.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5272
* Avoid version lock-in for libs for now by @schlessera in https://github.com/ampproject/amp-wp/pull/5273
* Update dependency @wordpress/components to v10.0.6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5275
* Update dependency @wordpress/edit-post to v3.21.7 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5181
* Update dependency @wordpress/e2e-test-utils to v4.11.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5180
* Add command to generate reference documentation by @schlessera in https://github.com/ampproject/amp-wp/pull/5274
* Update readme with new content for the plugin page by @pradeep910 in https://github.com/ampproject/amp-wp/pull/5160
* Fix iframe height on done screen of onboarding wizard by @pierlon in https://github.com/ampproject/amp-wp/pull/5280
* Hide Customizer panel collapse button label and improve positioning of AMP toggle by @westonruter in https://github.com/ampproject/amp-wp/pull/5284
* Fix supplying schema for options endpoint by @westonruter in https://github.com/ampproject/amp-wp/pull/5283
* Print amp-default.css via amp_post_template_css action instead of in style.php template by @westonruter in https://github.com/ampproject/amp-wp/pull/5282
* Make detection of invalid sizes/media attributes stricter by @schlessera in https://github.com/ampproject/amp-wp/pull/5287
* Update dependency source-map-loader to v1.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5298
* Ensure AMP_QUERY_VAR is defined for plugins that expect it by @westonruter in https://github.com/ampproject/amp-wp/pull/5294
* Update dependency optimize-css-assets-webpack-plugin to v5.0.4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5300
* Update dependency eslint to v7.8.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5303
* Accept removal of -moz-document at-rules in Twenty Nineteen by @westonruter in https://github.com/ampproject/amp-wp/pull/5305
* Update dependency eslint to v7.8.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5312
* Prevent catastrophic backtracing when purging obsolete data-amp attributes by @pierlon in https://github.com/ampproject/amp-wp/pull/5313
* Update dependency eslint-plugin-jsdoc to v30.3.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5317
* Update Pinterest embed URL regex by @pierlon in https://github.com/ampproject/amp-wp/pull/5299
* In editor, make "Review issues" link open in a new tab by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5319
* Apply post-processing if html tag contains AMP attribute by @pierlon in https://github.com/ampproject/amp-wp/pull/5316
* Surface exceptions and end failed responses with a 500 by @schlessera in https://github.com/ampproject/amp-wp/pull/5320
* Docs: Fix filtering of internal and deprecated elements during file parsing by @pierlon in https://github.com/ampproject/amp-wp/pull/5301
* Update dependency @wordpress/components to v10.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5324
* Update dependency @wordpress/compose to v3.20.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5325
* Fix enabling AMP-to-AMP linking when mobile redirection is active by @westonruter in https://github.com/ampproject/amp-wp/pull/5323
* Disable DevTools by default in reader mode; add amp_dev_tools_user_default_enabled filter by @westonruter in https://github.com/ampproject/amp-wp/pull/5333
* Ignore docs folder when code coverage is being processed  by @pierlon in https://github.com/ampproject/amp-wp/pull/5334
* Update dependency eslint-plugin-jest to v24 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5337
* Update dependency eslint-plugin-jsdoc to v30.3.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5342
* Disable widgets-block-editor when Reader theme loaded by @westonruter in https://github.com/ampproject/amp-wp/pull/5338
* Update dependency eslint-plugin-jsdoc to v30.3.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5345
* Remove instances of @return annotation in hook documentation by @pierlon in https://github.com/ampproject/amp-wp/pull/5344
* Fix test_add_block_source_comments with latest_posts dataset when Gutenberg installed from source by @westonruter in https://github.com/ampproject/amp-wp/pull/5346
* Update dependency postcss-loader to v4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5348
* Ensure robots meta tag is added to AMP legacy template by @westonruter in https://github.com/ampproject/amp-wp/pull/5339
* Allow test in Test_AMP_Core_Block_Handler to run now that WordPress/gutenberg#25026 has been merged by @pierlon in https://github.com/ampproject/amp-wp/pull/5347
* Settings screen: Add message for no suppressible plugins by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5349
* Only add_admin_menu_new_invalid_url_count when post type is show_in_menu by @westonruter in https://github.com/ampproject/amp-wp/pull/5336
* Ensure post_publish_timestamp in AMP_Post_Template is UTC for human_time_diff() by @westonruter in https://github.com/ampproject/amp-wp/pull/5335
* Cache error index counts and URL count in "At a Glance" widget by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5343
* Update button text used in the locked post dialog when editing a validated URL post by @pierlon in https://github.com/ampproject/amp-wp/pull/5354
* Update dependency @wordpress/block-editor to v4.4.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5175
* Update dependency @wordpress/hooks to v2.9.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5185
* Update dependency @wordpress/data to v4.23.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5326
* Update dependency mini-css-extract-plugin to v0.11.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5285
* Update dependency @wordpress/date to v3.11.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5327
* Update dependency @wordpress/icons to v2.5.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5329
* Update dependency @wordpress/edit-post to v3.22.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5332
* Update dependency postcss-loader to v4.0.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5352
* Update dependency eslint-plugin-jsdoc to v30.4.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5355
* Update dependency @wordpress/browserslist-config to v2.7.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5177
* Update dependency @wordpress/url to v2.18.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5189
* Update dependency postcss-nested to v4.2.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4985
* Ensure amp_is_available() returns false when accessing Database Repair screen by @westonruter in https://github.com/ampproject/amp-wp/pull/5362
* Docs: Ensure the GitHub link to the source is formed correctly by @pierlon in https://github.com/ampproject/amp-wp/pull/5359
* Update dependency eslint-plugin-react-hooks to v4.1.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5364
* Update dependency eslint-plugin-jsdoc to v30.4.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5365
* Wizard: Override reader mode selection and re-set page index before reaching done screen by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5361
* Update AMP validator spec to 2008290323001 and improve i-amphtml-* sanitization by @westonruter in https://github.com/ampproject/amp-wp/pull/5356
* Update dependency mini-css-extract-plugin to v0.11.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5371
* Update dependency eslint-plugin-jsdoc to v30.4.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5370
* Update dependency eslint to v7.9.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5372
* Update dependency moment to v2.28.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5374
* Call error_get_last() prior to calling sanitizers to ensure fatal error is not masked by @westonruter in https://github.com/ampproject/amp-wp/pull/5375
* Identify the theme/plugin responsible for calling amp_is_available() too early by @westonruter in https://github.com/ampproject/amp-wp/pull/5289
* Update dependency eslint-plugin-jsdoc to v30.5.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5376
* Update dependency postcss to v8 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5380
* Update dependency postcss-loader to v4.0.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5382
* Update dependency autoprefixer to v10 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5383
* Update dependency postcss to v8.0.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5385
* Update dependency postcss to v8.0.4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5390
* Update dependency postcss to v8.0.5 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5391
* Validate and sanitize image candidates in srcset attribute by @pierlon in https://github.com/ampproject/amp-wp/pull/5366
* Gather required script components even for kept invalid markup by @westonruter in https://github.com/ampproject/amp-wp/pull/5388
* Patch the PHP-CSS-Parser library to correctly validate the `turn` unit by @pierlon in https://github.com/ampproject/amp-wp/pull/5392
* Ensure get_default_reader_themes returns an array and sets the array as a class attribute, and handle failed themes_api in UI by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5368
* Fix extraction of class names from string literals in [class] attributes by @westonruter in https://github.com/ampproject/amp-wp/pull/5403
* Update dependency postcss to v8.0.6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5408
* Update dependency postcss to v8.0.7 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5414
* Restore original `onOpen` callback if not featured image modal by @pierlon in https://github.com/ampproject/amp-wp/pull/5412
* Prevent enabling all post types for AMP when migrating to 2.0 when Reader mode active by @westonruter in https://github.com/ampproject/amp-wp/pull/5413
* Update dependency moment to v2.29.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5415
* Guard against infinite recursion error when validating AMP pages using a Reader theme by @westonruter in https://github.com/ampproject/amp-wp/pull/5410
* Introduce lint-staged by @kienstra in https://github.com/ampproject/amp-wp/pull/4441
* Update dependency postcss to v8.0.8 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5417
* Update dependency terser-webpack-plugin to v4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5163
* Update dependency postcss to v8.0.9 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5422
* Update dependency grunt to v1.3.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4995
* Run phpstan on staged PHP source files by @pierlon in https://github.com/ampproject/amp-wp/pull/5424
* Fix undefined index notice for some layout error titles by @westonruter in https://github.com/ampproject/amp-wp/pull/5425
* Update dependency eslint-plugin-react to v7.21.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5418
* Update dependency lint-staged to v10.4.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5419
* Update dependency eslint-plugin-jsdoc to v30.5.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5430
* Fix assertSimilarMarkup() helper and tests that it obfuscated by @schlessera in https://github.com/ampproject/amp-wp/pull/5421
* Add 'Mark as un/reviewed' buttons to URL validation bulk actions by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5429
* Update dependency eslint-plugin-react to v7.21.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5428
* Update dependency eslint to v7.10.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5433
* Update dependency postcss to v8.1.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5434
* Update dependency autoprefixer to v10.0.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5435
* Update dependency browserslist to v4.14.5 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4938
* Update dependency @babel/cli to v7.11.6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4957
* Update dependency @babel/polyfill to v7.11.5 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4960
* Update dependency webpack to v4.44.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5393
* Update dependency eslint-plugin-jest to v24.0.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5373
* Update dependency @wordpress/jest-puppeteer-axe to v1.9.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5188
* Update dependency eslint-plugin-jsdoc to v30.5.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5436
* Revert "Run phpstan on staged PHP source files" and add pre-commit composer script by @westonruter in https://github.com/ampproject/amp-wp/pull/5438
* Update dependency eslint-plugin-jsdoc to v30.6.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5437
* Update dependency eslint-plugin-jsdoc to v30.6.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5442
* Update dependency postcss to v8.1.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5446
* Update dependency eslint-plugin-jsdoc to v30.6.2 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5448
* Use current timestamp if post does not have a date by @pierlon in https://github.com/ampproject/amp-wp/pull/5450
* Update dependency postcss-loader to v4.0.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5451
* Update dependency mini-css-extract-plugin to v0.11.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5452
* Update dependency css-loader to v4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5095
* Update dependency @babel/core to v7.11.6 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4958
* Update dependency copy-webpack-plugin to v6.1.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4965
* Update dependency eslint-plugin-jsdoc to v30.6.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5455
* Update dependency copy-webpack-plugin to v6.2.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5454
* Update dependency @babel/plugin-proposal-class-properties to v7.10.4 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/4959
* Update dependency eslint-plugin-import to v2.22.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5440
* Add reference site export & import commands by @schlessera in https://github.com/ampproject/amp-wp/pull/5162
* Prevent tree-shaking amp-next-page styles when component used on page by @westonruter in https://github.com/ampproject/amp-wp/pull/5445
* Update dependency @wordpress/eslint-plugin to v7.2.1 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5184
* Fix the AMP Preview button not being shown in the block editor by @pierlon in https://github.com/ampproject/amp-wp/pull/5441
* Fix rendering translations in JS by @westonruter in https://github.com/ampproject/amp-wp/pull/5461
* Always normalize to use HTML5 doctype by @westonruter in https://github.com/ampproject/amp-wp/pull/5464
* Update dependency terser-webpack-plugin to v4.2.3 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5479
* Update dependency mini-css-extract-plugin to v0.12.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5478
* Add expiry to stylesheet cache transients so they are not autoloaded by @schlessera in https://github.com/ampproject/amp-wp/pull/5476
* Include additional sandbox tokens for converted iframes by @westonruter in https://github.com/ampproject/amp-wp/pull/5483
* Ensure iframes in embeds with aspect ratios get responsive layout by @westonruter in https://github.com/ampproject/amp-wp/pull/5486
* Update dependency sirbrillig/phpcs-variable-analysis to v2.9.0 by @renovate-bot in https://github.com/ampproject/amp-wp/pull/5481
* Improve string rendition of float numbers for sizers by @schlessera in https://github.com/ampproject/amp-wp/pull/5494
* Remove noncompulsory plugin headers by @pierlon in https://github.com/ampproject/amp-wp/pull/5491
* Default to ?amp=1 query parameter by @pierlon in https://github.com/ampproject/amp-wp/pull/4312
* Update how Imgur IDs are parsed by @pierlon in https://github.com/ampproject/amp-wp/pull/5485
* Add theme-unit-test reference site by @schlessera in https://github.com/ampproject/amp-wp/pull/5493
* Allow for tests to be run on PHP 8 by @pierlon in https://github.com/ampproject/amp-wp/pull/5475
* Settings screen: improve discoverability of save button by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5443
* Prevent AMP-to-AMP linking for link with Mustache template variables by @westonruter in https://github.com/ampproject/amp-wp/pull/5509
* Prevent generating invalid width/height for amp-iframe when fill layout is detected via inline style by @jenkoian in https://github.com/ampproject/amp-wp/pull/5513
* Fix typo class-amp-iframe-sanitizer.php by @Alexays in https://github.com/ampproject/amp-wp/pull/5522
* Bootstrap WP CLI in PHPUnit environment by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5524
* Raise validation error if width or height attribute is invalid by @pierlon in https://github.com/ampproject/amp-wp/pull/5516
* Skip Facebook embed test if oEmbed endpoint is down by @pierlon in https://github.com/ampproject/amp-wp/pull/5528
* Fix PHPUnit tests in WordPress 5.6-beta1 by @westonruter in https://github.com/ampproject/amp-wp/pull/5531
* Support @-moz-document url-prefix() Firefox CSS hack by transforming into @supports (-moz-appearance:meterbar) by @westonruter in https://github.com/ampproject/amp-wp/pull/5530
* Improve logic around WP core file imports to prevent fatal error by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5539
* Fix typo by @dritter in https://github.com/ampproject/amp-wp/pull/5535
* Temporarily force use of Composer v1 in Travis by @pierlon in https://github.com/ampproject/amp-wp/pull/5543
* Add buttons to copy error details to clipboard by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5500
* Update `amp_is_available()` to check for cron & CLI by @roborourke in https://github.com/ampproject/amp-wp/pull/5547
* Reregister Facebook embed handler by @pierlon in https://github.com/ampproject/amp-wp/pull/5548
* Use patches from GitHub to patch PHP-CSS-Parser by @pierlon in https://github.com/ampproject/amp-wp/pull/5556
* Add PreloadHeroImage Optimizer transformer by @schlessera in https://github.com/ampproject/amp-wp/pull/5350
* Fix CS issue in external library by @schlessera in https://github.com/ampproject/amp-wp/pull/5571
* Run tests via GitHub Actions by @pierlon in https://github.com/ampproject/amp-wp/pull/5201
* Update CI status badge in readme by @pierlon in https://github.com/ampproject/amp-wp/pull/5583
* Add /vendor to testPathIgnorePatterns for JS unit tests by @westonruter in https://github.com/ampproject/amp-wp/pull/5584
* Bump xwp/wp-dev-lib from 1.6.4 to 1.6.5 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5586
* Use external amp-toolbox library instead of lib/ subfolder by @schlessera in https://github.com/ampproject/amp-wp/pull/5582
* Bump browserslist from 4.14.5 to 4.14.7 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5587
* Bump postcss from 8.1.4 to 8.1.7 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5588
* Bump eslint-plugin-jsdoc from 30.7.3 to 30.7.7 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5580
* Bump civicrm/composer-downloads-plugin from 2.1.1 to 3.0.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5562
* Bump @wordpress/edit-post from 3.25.1 to 3.25.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5564
* Bump lint-staged from 10.5.0 to 10.5.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5569
* Bump css-loader from 5.0.0 to 5.0.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5576
* Bump @wordpress/block-editor from 5.1.1 to 5.1.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5567
* Bump copy-webpack-plugin from 6.2.1 to 6.3.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5572
* Bump @wordpress/icons from 2.5.0 to 2.8.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5570
* Bump eslint from 7.12.1 to 7.13.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5597
* Bump @wordpress/block-editor from 5.1.2 to 5.1.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5596
* Bump copy-webpack-plugin from 6.3.0 to 6.3.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5600
* Bump babel-jest from 26.6.1 to 26.6.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5577
* Bump core-js from 3.6.5 to 3.7.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5590
* Bump @wordpress/edit-post from 3.25.2 to 3.25.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5591
* Bump eslint-plugin-jest from 24.1.0 to 24.1.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5592
* Bump mini-css-extract-plugin from 1.2.1 to 1.3.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5594
* Bump autoprefixer from 10.0.1 to 10.0.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5593
* Bump babel-loader from 8.1.0 to 8.2.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5595
* Add support for Composer v2 by @pierlon in https://github.com/ampproject/amp-wp/pull/5568
* Update AMP validator spec to 2011140244000 by @westonruter in https://github.com/ampproject/amp-wp/pull/5608
* Bump puppeteer from 5.4.1 to 5.5.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5603
* Bump eslint-plugin-jsdoc from 30.7.7 to 30.7.8 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5604
* Bump @wordpress/edit-post from 3.25.3 to 3.25.4 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5607
* Bump copy-webpack-plugin from 6.3.1 to 6.3.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5613
* Bump postcss from 8.1.7 to 8.1.9 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5618
* Bump postcss-loader from 4.0.4 to 4.1.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5614
* Update Codecov configuration by @pierlon in https://github.com/ampproject/amp-wp/pull/5341
* Refactor URL validation CLI script to make parts reusable by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5306
* Bump @babel/core from 7.12.3 to 7.12.7 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5621
* Bump eslint from 7.13.0 to 7.14.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5620
* Bump @babel/cli from 7.12.1 to 7.12.7 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5622
* Bump postcss from 8.1.9 to 8.1.10 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5625
* Bump @babel/core from 7.12.7 to 7.12.8 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5623
* Bump lint-staged from 10.5.1 to 10.5.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5624
* Bump @babel/cli from 7.12.7 to 7.12.8 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5626
* Bump @babel/core from 7.12.8 to 7.12.9 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5628
* Bump core-js from 3.7.0 to 3.8.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5629
* Bump autoprefixer from 10.0.2 to 10.0.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5631
* Bump babel-loader from 8.2.1 to 8.2.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5632
* Bump autoprefixer from 10.0.3 to 10.0.4 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5635
* Bump cross-env from 7.0.2 to 7.0.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5644
* Bump jest-silent-reporter from 0.3.0 to 0.4.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5646
* Bump @wordpress/components from 11.1.1 to 11.1.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5642
* Bump rtlcss from 2.6.1 to 2.6.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5641
* Bump browserslist from 4.14.7 to 4.15.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5640
* Bump @wordpress/edit-post from 3.25.4 to 3.25.5 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5638
* Bump @wordpress/blocks from 6.24.1 to 6.24.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5643
* Bump @wordpress/block-editor from 5.1.3 to 5.1.4 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5639
* Remove apparently obsolete polldaddy subdomain oEmbed test by @westonruter in https://github.com/ampproject/amp-wp/pull/5654
* Update ataylorme/eslint-annotate-action to v1.1.2 by @pierlon in https://github.com/ampproject/amp-wp/pull/5656
* Bump @wordpress/e2e-test-utils from 4.15.0 to 4.15.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5645
* Bump @wordpress/components from 11.1.2 to 11.1.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5650
* Bump mini-css-extract-plugin from 1.3.1 to 1.3.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5660
* Preemptively add intrinsic layout support for amp-story-player by @westonruter in https://github.com/ampproject/amp-wp/pull/5659
* Bump core-js from 3.8.0 to 3.8.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5668
* Bump dealerdirect/phpcodesniffer-composer-installer from 0.7.0 to 0.7.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5665
* Bump eslint from 7.14.0 to 7.15.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5667
* Bump copy-webpack-plugin from 6.3.2 to 6.4.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5666
* Bump source-map-loader from 1.1.2 to 1.1.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5662
* Bump sirbrillig/phpcs-variable-analysis from 2.9.0 to 2.10.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5664
* Bump postcss from 8.1.10 to 8.1.14 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5655
* Bump @wordpress/edit-post from 3.25.5 to 3.25.6 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5652
* Bump @wordpress/block-editor from 5.1.4 to 5.1.5 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5653
* Bump lint-staged from 10.5.2 to 10.5.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5661
* Eliminate redundant legacy method of adding Schema.org metadata by @westonruter in https://github.com/ampproject/amp-wp/pull/5663
* Add support for the Twenty Twenty-One theme by @pierlon in https://github.com/ampproject/amp-wp/pull/5648
* Bump postcss from 8.1.14 to 8.2.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5674
* Bump uuid from 8.3.1 to 8.3.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5676
* Bump autoprefixer from 10.0.4 to 10.1.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5677
* Update Twenty Twenty-One mobile screenshot; make notice about dark mode toggle clearer; fix mobile switcher link on non-AMP by @pierlon in https://github.com/ampproject/amp-wp/pull/5680
* [Security] Bump ini from 1.3.5 to 1.3.7 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5684
* Bump postcss from 8.2.0 to 8.2.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5682
* Bump php-stubs/wordpress-stubs from 5.5.3 to 5.6.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5681
* Bump wp-cli/export-command from 2.0.4 to 2.0.5 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5673
* Bump wp-cli/extension-command from 2.0.13 to 2.0.14 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5672
* Remove unused NPM dependencies by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5669
* Bump browserslist from 4.15.0 to 4.16.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5687
* Bump @babel/core from 7.12.9 to 7.12.10 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5689
* Bump ampproject/amp-toolbox from 0.1.0 to 0.1.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5691
* Hide AMP Layout control if block does not have specified setting by @pierlon in https://github.com/ampproject/amp-wp/pull/5573
* Hide AMP Noloading toggle if block does not have specified setting by @pierlon in https://github.com/ampproject/amp-wp/pull/5574
* Set php and js coverage threshold to 0.1% by @pierlon in https://github.com/ampproject/amp-wp/pull/5670
* Improve diff output for PHP files by @westonruter in https://github.com/ampproject/amp-wp/pull/5694
* Bump sirbrillig/phpcs-variable-analysis from 2.10.0 to 2.10.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5695
* Replace amp-lightbox with an amp-bind solution for the mobile menu in Twenty Twenty-One by @pierlon in https://github.com/ampproject/amp-wp/pull/5692
* Persist focus on mobile menu button when toggling by @westonruter in https://github.com/ampproject/amp-wp/pull/5699
* Feature/5611 : Adding filters for featured image minimum height and width by @naveen17797 in https://github.com/ampproject/amp-wp/pull/5647
* Disable lazy-loading during AMP_Scribd_Embed_Handler_Test for WP 5.7-alpha by @westonruter in https://github.com/ampproject/amp-wp/pull/5705
* Catch InvalidService exception when amp_is_available() is called before plugins_loaded by @westonruter in https://github.com/ampproject/amp-wp/pull/5704
* Bump @wordpress/e2e-test-utils from 4.15.1 to 4.16.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5707
* Bump @wordpress/element from 2.18.0 to 2.19.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5708
* Update PWA plugin API calls for v0.6 by @westonruter in https://github.com/ampproject/amp-wp/pull/5657
* Bump @wordpress/scripts from 12.5.0 to 12.6.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5716
* Bump @wordpress/edit-post from 3.25.6 to 3.26.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5713
* Bump @wordpress/html-entities from 2.9.0 to 2.10.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5715
* Bump @wordpress/data from 4.25.0 to 4.26.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5714
* Bump @wordpress/dom-ready from 2.11.0 to 2.12.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5718
* Bump @wordpress/eslint-plugin from 7.3.0 to 7.4.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5709
* Bump @wordpress/date from 3.12.0 to 3.13.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5717
* Deprecate obsolete amp_post_template_add_analytics_script() by @westonruter in https://github.com/ampproject/amp-wp/pull/5722
* Bump postcss-import from 13.0.0 to 14.0.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5696
* Bump @wordpress/escape-html from 1.10.0 to 1.11.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5710
* Close Twenty Twenty and Twenty Twenty-One mobile menus when clicking on in-page anchor link menu items by @westonruter in https://github.com/ampproject/amp-wp/pull/5720
* Bump @wordpress/compose from 3.22.0 to 3.23.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5724
* Bump @wordpress/plugins from 2.23.0 to 2.24.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5725
* Bump @wordpress/url from 2.19.0 to 2.20.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5728
* Bump @wordpress/autop from 2.10.0 to 2.11.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5727
* Bump @wordpress/i18n from 3.16.0 to 3.17.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5723
* Bump @wordpress/hooks from 2.10.0 to 2.11.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5726
* Bump eslint from 7.15.0 to 7.16.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5733
* Bump @wordpress/babel-preset-default from 4.19.0 to 4.20.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5734
* Bump @wordpress/components from 11.1.3 to 12.0.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5736
* Bump eslint-plugin-jsdoc from 30.7.8 to 30.7.9 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5737
* Bump @wordpress/blocks from 6.24.2 to 6.25.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5739
* Fix attempting to echo and escape _ex() by @barryceelen in https://github.com/ampproject/amp-wp/pull/5730
* Bump @wordpress/api-fetch from 3.20.0 to 3.21.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5735
* Bump @wordpress/block-editor from 5.1.5 to 5.2.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5738
* Bump @wordpress/jest-puppeteer-axe from 1.10.0 to 2.0.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5711
* Bump @wordpress/icons from 2.8.0 to 2.9.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5712
* Eliminate no-global-event-listener ESLint warnings by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5732
* Add phpcs checks with WordPress-VIP-Go ruleset by @westonruter in https://github.com/ampproject/amp-wp/pull/5742
* Fix parsing of docblocks that contain code snippets by @pierlon in https://github.com/ampproject/amp-wp/pull/5743
* Only run PHPStan (on all PHP files) in pre-commit hook if there is a modified PHP file by @westonruter in https://github.com/ampproject/amp-wp/pull/5747
* Create background events for URL validation by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5515
* Add AMP plugin editor sidebar by @johnwatkins0 in https://github.com/ampproject/amp-wp/pull/5589
* Remove E2E test utils that are now available upstream by @pierlon in https://github.com/ampproject/amp-wp/pull/5754
* Bump postcss from 8.2.1 to 8.2.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5753
* Bump eslint-plugin-react from 7.21.5 to 7.22.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5752
* Bump eslint from 7.16.0 to 7.17.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5756
* Bump eslint-plugin-jsdoc from 30.7.9 to 30.7.13 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5757
* Bump @wordpress/data from 4.26.0 to 4.26.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5758
* Bump @wordpress/scripts from 12.6.0 to 12.6.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5761
* Bump @wordpress/api-fetch from 3.21.0 to 3.21.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5766
* Bump @wordpress/url from 2.20.0 to 2.21.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5760
* Bump @wordpress/blocks from 6.25.0 to 6.25.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5759
* Bump @wordpress/components from 12.0.0 to 12.0.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5764
* Bump @wordpress/plugins from 2.24.0 to 2.24.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5762
* Bump @wordpress/edit-post from 3.26.0 to 3.26.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5765
* Bump @wordpress/e2e-test-utils from 4.16.0 to 4.16.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5763
* Persist URL fragment during client-side mobile redirection and guard against infinite redirect by @westonruter in https://github.com/ampproject/amp-wp/pull/5775
* Remove amp-fit-text block setting by @pierlon in https://github.com/ampproject/amp-wp/pull/5729
* Harden hash comparison by using hash_equals() instead of === by @westonruter in https://github.com/ampproject/amp-wp/pull/5777
* Update amphtml spec to 68e4db07 by @westonruter in https://github.com/ampproject/amp-wp/pull/5703
* Bump @wordpress/compose from 3.23.0 to 3.23.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5769
* Bump postcss from 8.2.2 to 8.2.4 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5774
* Bump eslint-plugin-jsdoc from 30.7.13 to 31.0.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5773
* Bump google/cloud-storage from 1.23.0 to 1.23.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5778
* Bump @wordpress/block-editor from 5.2.0 to 5.2.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5768
* Bump eslint-plugin-jsdoc from 31.0.3 to 31.0.4 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5779
* Use wp_robots() instead of noindex() in WP 5.7 by @westonruter in https://github.com/ampproject/amp-wp/pull/5793
* Bump @wordpress/components from 12.0.1 to 12.0.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5799
* Add customization of Paired AMP URLs by @westonruter in https://github.com/ampproject/amp-wp/pull/5558
* Bump postcss-loader from 4.1.0 to 4.2.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5797
* Bump @wordpress/browserslist-config from 2.7.0 to 3.0.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5798
* Bump @wordpress/compose from 3.23.1 to 3.24.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5795
* Bump @wordpress/api-fetch from 3.21.1 to 3.21.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5794
* Bump sirbrillig/phpcs-variable-analysis from 2.10.1 to 2.10.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5785
* Bump eslint-plugin-jsdoc from 31.0.4 to 31.2.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5802
* Bump eslint from 7.17.0 to 7.18.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5787
* Update GitHub issue/PR templates by @westonruter in https://github.com/ampproject/amp-wp/pull/5806
* Prevent empty query var from causing false positive endpoint detection by @westonruter in https://github.com/ampproject/amp-wp/pull/5804
* Eliminate readme.txt in favor of just README.md by @westonruter in https://github.com/ampproject/amp-wp/pull/5807
* Add readme.txt transformation from README.md by @westonruter in https://github.com/ampproject/amp-wp/pull/5815
* Bump @wordpress/eslint-plugin from 7.4.0 to 8.0.0 (and fix new lint errors) by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5800
* Bump eslint-plugin-jsdoc from 31.2.1 to 31.4.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5817
* Bump @wordpress/url from 2.21.0 to 2.21.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5809
* Bump @wordpress/edit-post from 3.26.1 to 3.26.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5810
* Bump @wordpress/babel-preset-default from 4.20.0 to 5.0.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5808
* Bump @wordpress/plugins from 2.24.1 to 2.24.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5814
* Bump @wordpress/data from 4.26.1 to 4.26.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5812
* Bump @wordpress/blocks from 6.25.1 to 6.25.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5796
* Bump @wordpress/scripts from 12.6.1 to 13.0.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5818
* Prevent registration of deprecated AMP blocks that are not used in post by @pierlon in https://github.com/ampproject/amp-wp/pull/5575
* Fix test_decorate_shortcode_and_filter_source in WP 5.7-alpha after HTTPS migration commit by @westonruter in https://github.com/ampproject/amp-wp/pull/5837
* Include PreloadHeroImage among transformers omitted for SSR by @westonruter in https://github.com/ampproject/amp-wp/pull/5823
* Include sources for validation error formatted data by @pierlon in https://github.com/ampproject/amp-wp/pull/5835
* Normalize string and number literals in script text contents for validation errors by @westonruter in https://github.com/ampproject/amp-wp/pull/5836
* Bump @wordpress/element from 2.19.0 to 2.19.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5828
* Bump eslint-plugin-jsdoc from 31.4.0 to 31.6.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5830
* Bump @wordpress/jest-puppeteer-axe from 2.0.0 to 3.0.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5839
* Bump @wordpress/dependency-extraction-webpack-plugin from 3.0.0 to 3.0.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5829
* Prevent passing empty string as args to RecurringBackgroundTasks by @westonruter in https://github.com/ampproject/amp-wp/pull/5842
* Bump @wordpress/e2e-test-utils from 4.16.1 to 5.0.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5843
* Bump @wordpress/eslint-plugin from 8.0.0 to 8.0.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5833
* Bump @wordpress/icons from 2.9.0 to 2.9.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5827
* Bump @wordpress/date from 3.13.0 to 3.13.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5832
* Bump @wordpress/url from 2.21.1 to 2.21.2 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5849
* Bump @wordpress/api-fetch from 3.21.2 to 3.21.5 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5844
* Bump @wordpress/is-shallow-equal from 3.0.0 to 3.0.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5846
* Bump @wordpress/autop from 2.11.0 to 2.11.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5847
* Bump @wordpress/components from 12.0.2 to 12.0.5 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5848
* Strip path suffix from pagenum links to fix the posts pagination by @westonruter in https://github.com/ampproject/amp-wp/pull/5862
* Bump @wordpress/escape-html from 1.11.0 to 1.11.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5853
* Bump eslint from 7.18.0 to 7.19.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5855
* Bump @babel/core from 7.12.10 to 7.12.13 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5856
* Make parameters to Gutenberg filter callbacks more robust by @pierlon in https://github.com/ampproject/amp-wp/pull/5866
* Bump @wordpress/html-entities from 2.10.0 to 2.10.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5857
* Bump @babel/plugin-proposal-class-properties from 7.12.1 to 7.12.13 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5845
* Bump @wordpress/babel-preset-default from 5.0.0 to 5.0.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5858
* Bump @wordpress/i18n from 3.17.0 to 3.18.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5867
* Use just 'AMP' as plugin sidebar title instead of 'AMP for WordPress' by @westonruter in https://github.com/ampproject/amp-wp/pull/5870
* Bump @wordpress/edit-post from 3.26.2 to 3.26.6 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5872
* Bump lint-staged from 10.5.3 to 10.5.4 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5873
* Bump @wordpress/hooks from 2.11.0 to 2.11.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5874
* Bump @wordpress/data from 4.26.2 to 4.26.6 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5869
* Bump @wordpress/blocks from 6.25.2 to 7.0.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5865
* Bump @wordpress/scripts from 13.0.1 to 13.0.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5863
* Bump @wordpress/block-editor from 5.2.1 to 5.2.6 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5864
* Bump eslint-plugin-jsdoc from 31.6.0 to 31.6.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5868
* Bump @wordpress/browserslist-config from 3.0.0 to 3.0.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5875
* Harden AMP_Post_Type_Support::get_support_errors() to account for case where invalid post is supplied by @bantilan in https://github.com/ampproject/amp-wp/pull/5871
* Run ESLint on PR fork without generating report by @pierlon in https://github.com/ampproject/amp-wp/pull/5876
* Fix misplacement of AMP error count in editor by @pierlon in https://github.com/ampproject/amp-wp/pull/5887
* Bump phpcompatibility/phpcompatibility-wp from 2.1.0 to 2.1.1 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5878
* Bump @wordpress/compose from 3.24.0 to 3.24.3 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5884
* Bump eslint from 7.19.0 to 7.20.0 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5881
* Bump @wordpress/plugins from 2.24.2 to 2.24.5 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5883
* Bump @babel/core from 7.12.13 to 7.12.16 by @dependabot-preview in https://github.com/ampproject/amp-wp/pull/5882

## New Contributors
* @aidvu made their first contribution in https://github.com/ampproject/amp-wp/pull/4488
* @hansschuijff made their first contribution in https://github.com/ampproject/amp-wp/pull/4574
* @deepaklalwani97 made their first contribution in https://github.com/ampproject/amp-wp/pull/4693
* @itowhid06 made their first contribution in https://github.com/ampproject/amp-wp/pull/4759
* @pradeep910 made their first contribution in https://github.com/ampproject/amp-wp/pull/5160
* @jenkoian made their first contribution in https://github.com/ampproject/amp-wp/pull/5513
* @Alexays made their first contribution in https://github.com/ampproject/amp-wp/pull/5522
* @dritter made their first contribution in https://github.com/ampproject/amp-wp/pull/5535
* @roborourke made their first contribution in https://github.com/ampproject/amp-wp/pull/5547
* @naveen17797 made their first contribution in https://github.com/ampproject/amp-wp/pull/5647
* @barryceelen made their first contribution in https://github.com/ampproject/amp-wp/pull/5730
* @bantilan made their first contribution in https://github.com/ampproject/amp-wp/pull/5871

**Full Changelog**: https://github.com/ampproject/amp-wp/compare/1.5.0...2.2.0-RC1
