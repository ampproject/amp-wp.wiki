## 2.4.1

For the full list of issues and pull requests in this release, please see the [2.4.1 milestone](https://github.com/ampproject/amp-wp/milestone/64?closed=1) with [4 closed issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av2.4.1+is%3Aclosed+) and [10 merged pull requests](https://github.com/ampproject/amp-wp/pulls?q=is%3Apr+milestone%3Av2.4.1+is%3Amerged+-label%3Adependencies) (minus [dependency updates](https://github.com/ampproject/amp-wp/pulls?q=is%3Apr+milestone%3Av2.4.1+is%3Amerged+label%3Adependencies)).

## Changelog

* Add primary theme support features from `theme.json` for Reader theme. https://github.com/ampproject/amp-wp/issues/7471, https://github.com/ampproject/amp-wp/pull/7481
* Fix failure to parse complex CSS values. https://github.com/ampproject/amp-wp/pull/7487, https://github.com/ampproject/amp-wp/issues/7291
* Fix margin usage of `p.has-background` in legacy theme. https://github.com/ampproject/amp-wp/pull/7496
* Improve author avatar resolution and fix a11y issues in legacy theme. https://github.com/ampproject/amp-wp/pull/7492, https://github.com/ampproject/amp-wp/issues/7491
* Remove React 17 requirement for AfterActivationSiteScan service. https://github.com/ampproject/amp-wp/pull/7490, https://github.com/ampproject/amp-wp/issues/7489
* Add guard to avoid type errors due to null validation sources. https://github.com/ampproject/amp-wp/pull/7500
* Ignore codecov action to be run on @dependabot PRs. https://github.com/ampproject/amp-wp/pull/7498
* Fix flaky e2e tests. https://github.com/ampproject/amp-wp/pull/7488
* Fix PHPStan errors. https://github.com/ampproject/amp-wp/pull/7477
* Update test cases after Gutenberg 15.4.0 release. https://github.com/ampproject/amp-wp/pull/7502

## Props

Lovekesh Kumar (@thelovekesh), Maitreyie Chavan (@maitreyie-chavan), Milind More (@milindmore22), Pascal Birchler (@swissspidy),
Pavan Patil (@pavanpatil1), Weston Ruter (@westonruter)

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.4.0-built](https://github.com/ampproject/amp-wp/releases/tag/2.4.0-built).-->
