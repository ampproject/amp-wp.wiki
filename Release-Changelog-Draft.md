# v1.3.0

For the full list of issues and pull requests in this release, please see the [1.3 milestone](https://github.com/ampproject/amp-wp/milestone/18?closed=1), with over [145 closed issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av1.3+is%3Aclosed) and [135 merged pull requests](https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Amerged+is%3Apr+milestone%3Av1.3).

The major highlights in this release include:

## Stories Experience

For AMP Stories there have been [~24 pull requests](https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Apr+merged%3A%3C2019-09-16T18%3A50%3A00Z+is%3Aclosed+label%3A%22AMP+Stories%22+milestone%3Av1.3) merged (and [~24 issues closed](https://github.com/ampproject/amp-wp/issues?utf8=%E2%9C%93&q=is%3Aissue+closed%3A%3C2019-09-16T18%3A50%3A00Z+is%3Aclosed+label%3A%22AMP+Stories%22+milestone%3Av1.3+)) since the previous stable release. The most notable changes include:

* ✨ Add [AMP Story Page Attachments](https://amp.dev/documentation/components/amp-story/#amp-story-page-attachment). https://github.com/ampproject/amp-wp/issues/2782, https://github.com/ampproject/amp-wp/issues/1973 https://github.com/ampproject/amp-wp/pull/3035
* Add ability to resize from corners. https://github.com/ampproject/amp-wp/issues/2985
* Add support for drag & drop reordering of elements in layer panel. https://github.com/ampproject/amp-wp/issues/2784
* Add ability to copy/paste elements across pages. https://github.com/ampproject/amp-wp/issues/2785, https://github.com/ampproject/amp-wp/issues/2786, https://github.com/ampproject/amp-wp/issues/2996, https://github.com/ampproject/amp-wp/issues/2989, https://github.com/ampproject/amp-wp/issues/2990.
* Allow selection of arbitrary Google Fonts. https://github.com/ampproject/amp-wp/issues/2877, https://github.com/ampproject/amp-wp/issues/3026, https://github.com/ampproject/amp-wp/issues/3027
* Support assistive (alt) text for images/video. https://github.com/ampproject/amp-wp/issues/2983, https://github.com/ampproject/amp-wp/issues/3185, https://github.com/ampproject/amp-wp/issues/3186.
* Improve discoverability of background media. https://github.com/ampproject/amp-wp/issues/2699
* Add previewing of animations inside the editor. https://github.com/ampproject/amp-wp/issues/3069, https://github.com/ampproject/amp-wp/issues/3070.
* Add configuration for default page advancements at global and story level. https://github.com/ampproject/amp-wp/issues/1995
* Introduce `amp_story_head` action which runs where `wp_head` normally would, allowing plugins like Jetpack and WordPress SEO to augment stories with metadata. https://github.com/ampproject/amp-wp/issues/2968, https://github.com/ampproject/amp-wp/pull/3039, https://github.com/ampproject/amp-wp/pull/3175, https://github.com/Automattic/jetpack/pull/13416, https://github.com/Yoast/wordpress-seo/pull/13446.

As a reminder, you will need the latest version of the [Gutenberg plugin](https://wordpress.org/plugins/gutenberg/) installed (v5.9+ specifically) to use AMP Stories, since the AMP Stories editor uses bleeding-edge features of WordPress's block editor which are not yet in a WordPress core release.

## Website Experience

For the Website experience there have been [~43 pull requests](https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Apr+merged%3A%3C2019-09-16T18%3A50%3A00Z+is%3Aclosed+-label%3A%22AMP+Stories%22+milestone%3Av1.3+-involves%3Arenovate-bot+) merged (and [~21 issues closed](https://github.com/ampproject/amp-wp/issues?utf8=%E2%9C%93&q=is%3Aissue+closed%3A%3C2019-09-16T18%3A50%3A00Z+is%3Aclosed+-label%3A%22AMP+Stories%22+milestone%3Av1.3+)) since the previous stable release. The most notable changes include:

* ✨ Introduce support for the new [AMP dev mode](https://github.com/ampproject/amphtml/issues/20974), including integration with the admin bar so that it will no longer get mysteriously removed from pages for authenticated users when there is excessive CSS; add API for plugins to enable dev mode and indicate which elements should be exempted from validation as part of dev mode. https://github.com/ampproject/amp-wp/pull/3187, https://github.com/ampproject/amp-wp/issues/1921, https://github.com/Automattic/jetpack/pull/13450, https://github.com/google/site-kit-wp/pull/505
* Improve CLI commands; the `wp amp validate-site` command is now `wp amp validation run`. https://github.com/ampproject/amp-wp/pull/3056
* Improve generation of AMP pages in post-processor, including preventing the post-processor from running on HTML fragments and preventing scenarios here incomplete AMP pages are generated. https://github.com/ampproject/amp-wp/issues/1778, https://github.com/ampproject/amp-wp/pull/3039
* Update allowed tags/attributes from spec in amphtml 1908162134430. In addition to aforementioned AMP dev mode, remove restriction that `amp-sidebar` be a direct child of the body element, and allow `canvas` inside of `amp-script`. https://github.com/ampproject/amp-wp/pull/3084
* Prevent tree-shaking CSS selectors for dynamic attributes. https://github.com/ampproject/amp-wp/pull/3212
* Remove featured image cropping from the non-AMP Story editor. https://github.com/ampproject/amp-wp/pull/3177
* Use `layout=fill` when converting elements that have inline styles that indicate this layout. https://github.com/ampproject/amp-wp/pull/3209, https://github.com/ampproject/amp-wp/issues/3142
* Add warning notice to AMP settings screen when not using HTTPS. https://github.com/ampproject/amp-wp/issues/2006, https://github.com/ampproject/amp-wp/pull/3219.
* Show notice when a theme is designed for Reader mode, in the same way a notice is displayed when a theme is designed for Standard/Transitional modes. https://github.com/ampproject/amp-wp/pull/3188
* Add `amp_print_analytics` action triggering before printing entries as `<amp-analytics>`. https://github.com/ampproject/amp-wp/pull/3106
* Refactor tag-and-attribute sanitizer to use recursive depth-first post-order traversal, keeping track of the open elements to improve performance and facilitate validation. https://github.com/ampproject/amp-wp/pull/3243
* Improve validation error reporting for nested invalid elements. https://github.com/ampproject/amp-wp/issues/1493, https://github.com/ampproject/amp-wp/pull/3243
* Prevent enforcing validation constraints on element attributes containing Mustache variables when inside of `template` elements. https://github.com/ampproject/amp-wp/issues/3137, https://github.com/ampproject/amp-wp/pull/3243
* Improve validation of URLs. https://github.com/ampproject/amp-wp/pull/3151
* Add missing lightbox attributes & node on aligned image blocks, and fix lightbox on file-linked galleries. https://github.com/ampproject/amp-wp/pull/3099, https://github.com/ampproject/amp-wp/pull/3097.
* Improve reliability of plugin build task. https://github.com/ampproject/amp-wp/pull/3183

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera), [Alberto Medina](https://github.com/amedina), [Ben Bowler](https://github.com/benbowler), [Cathi Bosco](https://github.com/cathibosco), [Claudio Sossi](https://github.com/csossi), [Evan Mattson](https://github.com/aaemnnosttv), [Jaroslav Polakovič](https://github.com/dero), [Jonny Harris](https://github.com/spacedmonkey), [Mackenzie Hartung](https://github.com/MackenzieHartung), [Miina Sikk](https://github.com/miina), [Morten Barklund](https://github.com/barklund), [Pascal Birchler](https://github.com/swissspidy), [Paul Schreiber](https://github.com/paulschreiber), [Ryan Kienstra](https://github.com/kienstra), [Thierry Muller](https://github.com/ThierryA), [Thrijith Thankachan](https://github.com/thrijith), [Vinay Mahagaokar](https://github.com/vinaymahag), and [Weston Ruter](https://github.com/westonruter).

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://codex.wordpress.org/Plugins_Add_New_Screen#Upload_Plugins). Once active, enable the AMP Stories feature from the AMP admin settings screen.

<!--To install as a Git submodule, consider [1.3.0-built](https://github.com/ampproject/amp-wp/releases/tag/1.3.0-beta1-built).-->













# v1.3-RC2

This is the second release candidate of v1.3, following [1.3-RC1](https://github.com/ampproject/amp-wp/releases/tag/1.3-RC1). For the full list of issues and pull requests in this release, please see the [1.3 milestone](https://github.com/ampproject/amp-wp/milestone/18?closed=1), with ~186 issues and pull requests. Please review the [1.3-beta1 release notes](https://github.com/ampproject/amp-wp/releases/tag/1.3-beta1). Since RC1, there have been [12 closed issues and merged pull requests](https://github.com/ampproject/amp-wp/issues?utf8=%E2%9C%93&q=closed%3A2019-09-18T20%3A48%3A53Z..2019-09-24T19%3A05%3A04Z+is%3Aclosed+milestone%3Av1.3+-involves%3Arenovate-bot), including:

* Improve accessibility and implement automated accessibility testing using Axe. https://github.com/ampproject/amp-wp/pull/3294, https://github.com/ampproject/amp-wp/issues/3301
* Prevent selection of unsupported video types when inserting background video. https://github.com/ampproject/amp-wp/issues/3308, https://github.com/ampproject/amp-wp/pull/3314
* Prevent `the_content` filters from adding content which causes the `amp-story` element and `amp-story-page` element to be removed from the page. https://github.com/ampproject/amp-wp/issues/3321, https://github.com/ampproject/amp-wp/pull/3336
* Fix `excessive_css` validation error which occurred upon selecting a custom font in a story. https://github.com/ampproject/amp-wp/pull/3328
* Improve handling of Stories in Compatibility Tool, including allowing a validation error to be rejected without an infinite redirect ensuing on the frontend. https://github.com/ampproject/amp-wp/pull/3329
* Ensure all AMP scripts (including `v0.js`) get moved to the `head`; this prevents a validation error for an invalid `script` from appearing when adding a Latest Stories block to a page. https://github.com/ampproject/amp-wp/pull/3334

## Installation

You can install the `amp.zip` build below by [uploading it in the WordPress admin](https://codex.wordpress.org/Plugins_Add_New_Screen#Upload_Plugins). Once active, enable the AMP Stories feature from the AMP admin settings screen.

<!--To install as a Git submodule, consider [1.3-RC2-built](https://github.com/ampproject/amp-wp/releases/tag/1.3-RC2-built).-->













# v1.3-RC1

For the full list of issues and pull requests in this release, please see the [1.3 milestone](https://github.com/ampproject/amp-wp/milestone/18?closed=1), with ~175 issues and pull requests. Please review the [1.3-beta1 release notes](https://github.com/ampproject/amp-wp/releases/tag/1.3-beta1). Since beta1, there have been [11 closed issues and merged pull requests](https://github.com/ampproject/amp-wp/issues?utf8=%E2%9C%93&q=closed%3A2019-09-16T18%3A50%3A00Z..2019-09-18T20%3A00%3A00Z+is%3Aclosed+milestone%3Av1.3+-involves%3Arenovate-bot), including:

* Fix resize for non-fit text box in Stories. https://github.com/ampproject/amp-wp/pull/3259, https://github.com/ampproject/amp-wp/issues/3199
* Fix issue with keyboard cut to clipboard in Stories. https://github.com/ampproject/amp-wp/pull/3246, https://github.com/ampproject/amp-wp/issues/3250
* Strip 100% width/height from layout=fill elements. https://github.com/ampproject/amp-wp/pull/3295, https://github.com/ampproject/amp-wp/issues/3277
* Remove unused Google Fonts SVGs. https://github.com/ampproject/amp-wp/pull/3289
* Use `template_dir` consistently as signal for Transitional mode. https://github.com/ampproject/amp-wp/pull/3286 

## Installation

You can install the `amp.zip` build below by [uploading it in the WordPress admin](https://codex.wordpress.org/Plugins_Add_New_Screen#Upload_Plugins). Once active, enable the AMP Stories feature from the AMP admin settings screen.

<!--To install as a Git submodule, consider [1.3-RC1-built](https://github.com/ampproject/amp-wp/releases/tag/1.3-RC1-built).-->

# v1.3-beta1

For the full list of issues and pull requests in this release, please see the [1.3 milestone](https://github.com/ampproject/amp-wp/milestone/18?closed=1), with over 120 issues and pull requests.

## Stories Experience

For AMP Stories there have been [~24 pull requests](https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Apr+merged%3A%3C2019-09-16T18%3A50%3A00Z+is%3Aclosed+label%3A%22AMP+Stories%22+milestone%3Av1.3) merged (and [~24 issues closed](https://github.com/ampproject/amp-wp/issues?utf8=%E2%9C%93&q=is%3Aissue+closed%3A%3C2019-09-16T18%3A50%3A00Z+is%3Aclosed+label%3A%22AMP+Stories%22+milestone%3Av1.3+)) since the previous stable release. The most notable changes include:

* ✨ Add [AMP Story Page Attachments](https://amp.dev/documentation/components/amp-story/#amp-story-page-attachment). https://github.com/ampproject/amp-wp/issues/2782, https://github.com/ampproject/amp-wp/issues/1973 https://github.com/ampproject/amp-wp/pull/3035
* Add ability to resize from corners. https://github.com/ampproject/amp-wp/issues/2985
* Add support for drag & drop reordering of elements in layer panel. https://github.com/ampproject/amp-wp/issues/2784
* Add ability to copy/paste elements across pages. https://github.com/ampproject/amp-wp/issues/2785, https://github.com/ampproject/amp-wp/issues/2786, https://github.com/ampproject/amp-wp/issues/2996, https://github.com/ampproject/amp-wp/issues/2989, https://github.com/ampproject/amp-wp/issues/2990.
* Allow selection of arbitrary Google Fonts. https://github.com/ampproject/amp-wp/issues/2877, https://github.com/ampproject/amp-wp/issues/3026, https://github.com/ampproject/amp-wp/issues/3027
* Support assistive (alt) text for images/video. https://github.com/ampproject/amp-wp/issues/2983, https://github.com/ampproject/amp-wp/issues/3185, https://github.com/ampproject/amp-wp/issues/3186.
* Improve discoverability of background media. https://github.com/ampproject/amp-wp/issues/2699
* Add previewing of animations inside the editor. https://github.com/ampproject/amp-wp/issues/3069, https://github.com/ampproject/amp-wp/issues/3070.
* Add configuration for default page advancements at global and story level. https://github.com/ampproject/amp-wp/issues/1995
* Introduce `amp_story_head` action which runs where `wp_head` normally would, allowing plugins like Jetpack and WordPress SEO to augment stories with metadata. https://github.com/ampproject/amp-wp/issues/2968, https://github.com/ampproject/amp-wp/pull/3039, https://github.com/ampproject/amp-wp/pull/3175, https://github.com/Automattic/jetpack/pull/13416, https://github.com/Yoast/wordpress-seo/pull/13446.

As a reminder, you will need the latest version of the [Gutenberg plugin](https://wordpress.org/plugins/gutenberg/) installed (v5.9+ specifically) to use AMP Stories, since the AMP Stories editor uses bleeding-edge features of WordPress's block editor which are not yet in a WordPress core release.

## Website Experience

For the Website experience there have been [~43 pull requests](https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Apr+merged%3A%3C2019-09-16T18%3A50%3A00Z+is%3Aclosed+-label%3A%22AMP+Stories%22+milestone%3Av1.3+-involves%3Arenovate-bot+) merged (and [~21 issues closed](https://github.com/ampproject/amp-wp/issues?utf8=%E2%9C%93&q=is%3Aissue+closed%3A%3C2019-09-16T18%3A50%3A00Z+is%3Aclosed+-label%3A%22AMP+Stories%22+milestone%3Av1.3+)) since the previous stable release. The most notable changes include:

* ✨ Introduce support for the new [AMP dev mode](https://github.com/ampproject/amphtml/issues/20974), including integration with the admin bar so that it will no longer get mysteriously removed from pages for authenticated users when there is excessive CSS; add API for plugins to enable dev mode and indicate which elements should be exempted from validation as part of dev mode. https://github.com/ampproject/amp-wp/pull/3187, https://github.com/ampproject/amp-wp/issues/1921, https://github.com/Automattic/jetpack/pull/13450, https://github.com/google/site-kit-wp/pull/505
* Improve CLI commands; the `wp amp validate-site` command is now `wp amp validation run`. https://github.com/ampproject/amp-wp/pull/3056
* Improve generation of AMP pages in post-processor, including preventing the post-processor from running on HTML fragments and preventing scenarios here incomplete AMP pages are generated. https://github.com/ampproject/amp-wp/issues/1778, https://github.com/ampproject/amp-wp/pull/3039
* Update allowed tags/attributes from spec in amphtml 1908162134430. https://github.com/ampproject/amp-wp/pull/3084
* Prevent tree-shaking CSS selectors for dynamic attributes. https://github.com/ampproject/amp-wp/pull/3212
* Remove featured image cropping from the non-AMP Story editor. https://github.com/ampproject/amp-wp/pull/3177
* Use `layout=fill` when converting elements that have inline styles that indicate this layout. https://github.com/ampproject/amp-wp/pull/3209, https://github.com/ampproject/amp-wp/issues/3142
* Add warning notice to AMP settings screen when not using HTTPS. https://github.com/ampproject/amp-wp/issues/2006, https://github.com/ampproject/amp-wp/pull/3219.
* Show notice when a theme is designed for Reader mode, in the same way a notice is displayed when a theme is designed for Standard/Transitional modes. https://github.com/ampproject/amp-wp/pull/3188
* Add `amp_print_analytics` action triggering before printing entries as `<amp-analytics>`. https://github.com/ampproject/amp-wp/pull/3106
* Refactor tag-and-attribute sanitizer to use recursive depth-first post-order traversal, keeping track of the open elements to improve performance and facilitate validation. https://github.com/ampproject/amp-wp/pull/3243
* Improve validation error reporting for nested invalid elements. https://github.com/ampproject/amp-wp/issues/1493, https://github.com/ampproject/amp-wp/pull/3243
* Prevent enforcing validation constraints on element attributes containing Mustache variables when inside of `template` elements. https://github.com/ampproject/amp-wp/issues/3137, https://github.com/ampproject/amp-wp/pull/3243
* Improve validation of URLs. https://github.com/ampproject/amp-wp/pull/3151
* Add missing lightbox attributes & node on aligned image blocks, and fix lightbox on file-linked galleries. https://github.com/ampproject/amp-wp/pull/3099, https://github.com/ampproject/amp-wp/pull/3097.
* Improve reliability of plugin build task. https://github.com/ampproject/amp-wp/pull/3183

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera),
[Alberto Medina](https://github.com/amedina),
[Ben Bowler](https://github.com/benbowler),
[Cathi Bosco](https://github.com/cathibosco),
[Claudio Sossi](https://github.com/csossi),
[Evan Mattson](https://github.com/aaemnnosttv),
[Jaroslav Polakovič](https://github.com/dero),
[Jonny Harris](https://github.com/spacedmonkey),
[Mackenzie Hartung](https://github.com/MackenzieHartung),
[Miina Sikk](https://github.com/miina),
[Morten Barklund](https://github.com/barklund),
[Pascal Birchler](https://github.com/swissspidy),
[Paul Schreiber](https://github.com/paulschreiber),
[Ryan Kienstra](https://github.com/kienstra),
[Thierry Muller](https://github.com/ThierryA),
[Thrijith Thankachan](https://github.com/thrijith),
[Vinay Mahagaokar](https://github.com/vinaymahag),
and [Weston Ruter](https://github.com/westonruter).

## Installation

You can then install the `amp.zip` build below by [uploading it in the WordPress admin](https://codex.wordpress.org/Plugins_Add_New_Screen#Upload_Plugins). Once active, enable the AMP Stories feature from the AMP admin settings screen.

<!--To install as a Git submodule, consider [1.3-beta1-built](https://github.com/ampproject/amp-wp/releases/tag/1.3-beta1-built).-->
