This is the first release candidate pre-release for the v1.5. For the full list of changes in this release, please see the [1.5 milestone](https://github.com/ampproject/amp-wp/milestone/24?closed=1), with over [72 closed issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+closed%3A%3C2020-03-23T19%3A00%3A00Z+is%3Aclosed+milestone%3Av1.5) and [94 merged pull requests](https://github.com/ampproject/amp-wp/issues?q=merged%3A%3C2020-03-23T19%3A00%3A00Z+is%3Amerged+milestone%3Av1.5+-author%3Arenovate-bot).

## Optimizer

* Enable generation of Optimized (aka Transformed) AMP pages. https://github.com/ampproject/amp-wp/issues/958
* Remove duplicate script entries. https://github.com/ampproject/amp-wp/pull/3732
* Remove scripts for components that were not detected in output buffer. https://github.com/ampproject/amp-wp/pull/3705

## Reader Mode

* Pass entire Reader mode templates through post-processor. https://github.com/ampproject/amp-wp/pull/3781
* CSS in Reader mode is not minified. https://github.com/ampproject/amp-wp/issues/688
* build_post_featured_image() runs unnecessarily. https://github.com/ampproject/amp-wp/issues/732

## Validation

* Expose reason for why a validation error is raised. https://github.com/ampproject/amp-wp/issues/1420
* Add support for `mandatory_oneof` and `mandatory_anyof` attribute constraints. https://github.com/ampproject/amp-wp/issues/938


## Embeds

* Provide a placeholder element for Twitter embeds. https://github.com/ampproject/amp-wp/pull/1753
* Improve handling of YouTube embeds. https://github.com/ampproject/amp-wp/pull/3358

## Editor

* Add an 'AMP Preview' button to the block editor. https://github.com/ampproject/amp-wp/pull/3323, https://github.com/ampproject/amp-wp/pull/3392


## Other

* Support WordPress installs with non-UTF-8 charsets. https://github.com/ampproject/amp-wp/issues/855
* Add AMP on protected posts. https://github.com/ampproject/amp-wp/pull/3697

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

...

## Installation

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://codex.wordpress.org/Plugins_Add_New_Screen#Upload_Plugins).

<!--To install as a Git submodule, consider [1.5.0-RC1-built](https://github.com/ampproject/amp-wp/releases/tag/1.5.0-RC1-built).-->