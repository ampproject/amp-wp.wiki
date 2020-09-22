# 2.0.4

This is another quick follow up on last week's [2.0.3](https://github.com/ampproject/amp-wp/releases/tag/2.0.3) release. The [2.0.4 milestone](https://github.com/ampproject/amp-wp/milestone/44?closed=1) includes three changes. See [full diff of changes](https://github.com/ampproject/amp-wp/compare/2.0.3...2.0.4).

## Changelog

* Guard against infinite recursion error when validating AMP pages using a Reader theme. https://github.com/ampproject/amp-wp/issues/5409, https://github.com/ampproject/amp-wp/pull/5410
* Prevent enabling non-`post` content types when Reader mode are upgraded and have options migrated from 1.x to 2.0. https://github.com/ampproject/amp-wp/pull/5413
* Fix selection of previously-selected files in media library modal. https://github.com/ampproject/amp-wp/issues/5379, https://github.com/ampproject/amp-wp/pull/5412

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera) (schlessera), [Alberto Medina](https://github.com/amedina) (amedina), [John Watkins](https://github.com/johnwatkins0) (johnwatkins0), [Joshua Wold](https://github.com/jwold) (jwold), [Pierre Gordon](https://github.com/pierlon) (pierlon), [Weston Ruter](https://github.com/westonruter) (westonruter)

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.0.3-built](https://github.com/ampproject/amp-wp/releases/tag/2.0.4-built).-->