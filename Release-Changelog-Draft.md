# v1.2.1-beta2

This is the second beta of version 1.2.1 of the AMP plugin.

For AMP Stories, there have been [XYZ+ pull requests] merged since [1.2.1-beta1](https://github.com/ampproject/amp-wp/releases/tag/1.2.1-beta1). The most notable changes include:

* Automatic extraction of poster images when uploading videos. https://github.com/ampproject/amp-wp/issues/903.
* Improved styling and positioning of the Call to Action block. https://github.com/ampproject/amp-wp/issues/2706.
* Prevent story templates from appearing in the reusable blocks section of the regular block editor. https://github.com/ampproject/amp-wp/issues/2873.
* Fixes animation order functionality in the editor. https://github.com/ampproject/amp-wp/pull/2906.
* Improve compatibility with Gutenberg 6.3.0. https://github.com/ampproject/amp-wp/pull/2919, https://github.com/ampproject/amp-wp/pull/3020.
* Ensure additional story images and fallback publisher image are included in schema.org metadata. https://github.com/ampproject/amp-wp/pull/2930.
* Improved usability of reordering elements in the layers panel. https://github.com/ampproject/amp-wp/pull/2920.
* New "snapping" feature that makes it easy to nicely rotate elements. https://github.com/ampproject/amp-wp/pull/2967.

For general AMP changes, there have been [XYZ+ pull requests]() merged since 1.2.1-beta1. Some changes to highlight include:

* Fixed an incompatibility with the columns block in the regular block editor. https://github.com/ampproject/amp-wp/issues/2870.
* Prevent exceptions when dealing with invalid attributes on DOM elements. https://github.com/ampproject/amp-wp/issues/2866.
* Added missing `alt` attribute to `amp-img` elements in carousel generated via gallery shortcode. https://github.com/ampproject/amp-wp/issues/2848.
* Fix handling of bound `amp-bind` attributes in self-closing tags. https://github.com/ampproject/amp-wp/pull/2854.
* Improves sizing of differently shaped images in a gallery carousel. https://github.com/ampproject/amp-wp/pull/2864.
* Improve RTL support on both the frontend and backend. https://github.com/ampproject/amp-wp/pull/2977
* Improve handling of unlisted Vimeo videos https://github.com/ampproject/amp-wp/pull/2986.
* Always hide AMP admin menu item and compatibility tool menu items for non-admins role. https://github.com/ampproject/amp-wp/pull/3005.
* Updated the amphtml validator spec to v1907301630320. https://github.com/ampproject/amp-wp/pull/3003.

For the full list of issues and pull requests in this release, please see the [1.2.1 milestone](https://github.com/ampproject/amp-wp/milestone/19?closed=1), with over 140 issues and pull requests. The major highlights in this release include:

Please review the [v1.2.1 milestone](https://github.com/ampproject/amp-wp/milestone/19) for what else to expect in the subsequent stable release. See also diff [1.2.1-beta1...1.2.1-beta2](https://github.com/ampproject/amp-wp/compare/1.2.1-beta1...1.2.1-beta2).

As a reminder, you will need the latest version of the [Gutenberg plugin](https://wordpress.org/plugins/gutenberg/) installed (v5.8+ specifically) to use AMP Stories, since the AMP Stories editor uses bleeding-edge features of WordPress's block editor which are not yet in a WordPress core release. You can then install the `amp.zip` build below by [uploading it in the WordPress admin](https://codex.wordpress.org/Plugins_Add_New_Screen#Upload_Plugins). Once active, enable the AMP Stories feature from the AMP admin settings screen.

To install as a Git submodule, consider [1.2.1-beta2-built](https://github.com/ampproject/amp-wp/releases/tag/1.2.1-beta2-built).

_The 1.2.1 stable release is due by August 20th, 2019._
