# v1.2.1-RC1

This is the first release candidate of version 1.2.1 of the AMP plugin, following [1.2.1-beta2](https://github.com/ampproject/amp-wp/releases/tag/1.2.1-beta2) and [1.2.1-beta1](https://github.com/ampproject/amp-wp/releases/tag/1.2.1-beta1).

For AMP Stories there have been [~5 pull requests](https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Apr+merged%3A2019-08-13T19%3A52%3A00Z..2019-08-20T19%3A00%3A00Z+is%3Aclosed+label%3A%22AMP+Stories%22+milestone%3Av1.2.1+) merged (and [~5 issues closed](https://github.com/ampproject/amp-wp/issues?utf8=%E2%9C%93&q=is%3Aissue+closed%3A2019-08-13T19%3A52%3A00Z..2019-08-20T19%3A00%3A00Z+is%3Aclosed+label%3A%22AMP+Stories%22+milestone%3Av1.2.1+)) since the previous pre-release. The most notable changes include:

* Add inline text color support (flat text background scrim). https://github.com/ampproject/amp-wp/pull/3033
* Require double click (or just two clicks) for editing. https://github.com/ampproject/amp-wp/pull/2863
* Harden logic for normalizing image metadata before adding story images. https://github.com/ampproject/amp-wp/pull/3049
* Improve story page background media with image srcset, reduced image size, and a11y text. https://github.com/ampproject/amp-wp/pull/3006
* Wait until content loaded before calculating font size. https://github.com/ampproject/amp-wp/pull/3052

For general AMP changes, there have been [~2 pull requests](https://github.com/ampproject/amp-wp/pulls?q=is%3Apr+merged%3A2019-08-13T19%3A52%3A00Z..2019-08-20T19%3A00%3A00Z+is%3Aclosed+-label%3A%22AMP+Stories%22+-author%3Arenovate-bot+milestone%3Av1.2.1) merged (and [~0 issues closed](https://github.com/ampproject/amp-wp/issues?utf8=%E2%9C%93&q=is%3Aissue+closed%3A2019-08-13T19%3A52%3A00Z..2019-08-20T19%3A00%3A00Z+is%3Aclosed+-label%3A%22AMP+Stories%22+milestone%3Av1.2.1+)) since 1.2.1-beta2. Some changes to highlight include:

* Prevent tree shaking any CSS selectors based on the descendants of amp-script elements. https://github.com/ampproject/amp-wp/pull/3034

Please review the [v1.2.1 milestone](https://github.com/ampproject/amp-wp/milestone/19) for what else to expect in the subsequent stable release. See also diff [1.2.1-beta2...1.2.1-RC1](https://github.com/ampproject/amp-wp/compare/1.2.1-beta2...1.2.1-RC1).

As a reminder, you will need the latest version of the [Gutenberg plugin](https://wordpress.org/plugins/gutenberg/) installed (v5.8+ specifically) to use AMP Stories, since the AMP Stories editor uses bleeding-edge features of WordPress's block editor which are not yet in a WordPress core release. You can then install the `amp.zip` build below by [uploading it in the WordPress admin](https://codex.wordpress.org/Plugins_Add_New_Screen#Upload_Plugins). Once active, enable the AMP Stories feature from the AMP admin settings screen.

<!--To install as a Git submodule, consider [1.2.1-RC1-built](https://github.com/ampproject/amp-wp/releases/tag/1.2.1-RC1-built).-->

_The 1.2.1 stable release is due by late August._