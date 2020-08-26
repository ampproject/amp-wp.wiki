# 2.0.0-RC2

This is the second release candidate for v2.0. For an in-depth overview of the changes in v2.0 as a whole, please see the [v2.0.0-beta1 release notes](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta1) as well the [v2.0.0-beta2](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta2), [v2.0.0-beta3](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta3), and [v2.0.0-RC1](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-RC1) changelogs. Also compare the [diff between RC1 and RC2](https://github.com/ampproject/amp-wp/compare/2.0.0-RC1...2.0.0-RC1).

Since the first release candidate beta, an additional [5 issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av2.0+closed%3A2020-08-15T04%3A00%3A00Z..2020-08-26T00%3A30%3A00Z) have been closed and [14 pull requests](https://github.com/ampproject/amp-wp/pulls?q=milestone%3Av2.0+is%3Amerged+-label%3Adependencies+merged%3A2020-08-15T04%3A00%3A00Z..2020-08-26T00%3A30%3A00Z) have been merged. For the entirety of what is coming in this release, see the [2.0 milestone](https://github.com/ampproject/amp-wp/milestone/28).

Please [report](https://github.com/ampproject/amp-wp/issues/new/choose) any [issues](https://github.com/ampproject/amp-wp/issues) you encounter while testing! **The scheduled release date for v2.0.0 final is August ~18th~ ~25th~ _26th_.**

## Changelog

### Reader Mode

* Default to tablet device preview when opening legacy AMP Customizer. https://github.com/ampproject/amp-wp/issues/5257, https://github.com/ampproject/amp-wp/pull/5258
* Prevent `wp_print_service_workers()` from happening at `wp_print_footer_scripts` in legacy Reader mode. https://github.com/ampproject/amp-wp/pull/5270

### Settings Screen and Onboarding Wizard

* Ensure that success notice is displayed after repeated saves on settings screen. https://github.com/ampproject/amp-wp/issues/5264, https://github.com/ampproject/amp-wp/pull/5265

### Mobile Redirection

* Ensure the mobile version switcher link is styled properly in all core themes. https://github.com/ampproject/amp-wp/issues/5251, https://github.com/ampproject/amp-wp/pull/5255

### CSS

* Fix layout bug with navigation menu in Twenty Twelve by replacing focus selector with a common class selector when used in a descendant combinator. https://github.com/ampproject/amp-wp/issues/5246, https://github.com/ampproject/amp-wp/pull/5248

### Validation

* Cherry pick AMP validator spec update to fix validation of `loop` attribute for `amp-bodymovin-animation` component. https://github.com/ampproject/amp-wp/issues/5245, https://github.com/ampproject/amp-wp/pull/5267

### Developer Tools

* Remove checkbox column from error index since bulk actions removed. https://github.com/ampproject/amp-wp/pull/5266
* Only show fatal errors on Validated URL screen when `WP_DEBUG_DISPLAY` is enabled. https://github.com/ampproject/amp-wp/pull/5243

### Optimizer

* Reverse style traversal when turning sizes attribute into CSS. https://github.com/ampproject/amp-wp/pull/5263

### Documentation

* Update link to analytics documentation. https://github.com/ampproject/amp-wp/pull/5262
* Add missing internal tags on deprecated code. https://github.com/ampproject/amp-wp/pull/5261
* Annotate `AnalyticsOptionsSubmenu` class as internal. https://github.com/ampproject/amp-wp/pull/5260
* Add missing `@internal` tag to function in bootstrap file. https://github.com/ampproject/amp-wp/pull/5259

### Tech Debt

* Remove unused `REMOVED_SOURCES` constant. https://github.com/ampproject/amp-wp/pull/5269

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera) (schlessera), [Alberto Medina](https://github.com/amedina) (amedina), [John Watkins](https://github.com/johnwatkins0) (johnwatkins0), [Joshua Wold](https://github.com/jwold) (jwold), [Kasper Myram](https://github.com/kmyram) (kmyram), [Pierre Gordon](https://github.com/pierlon) (pierlon), [Weston Ruter](https://github.com/westonruter) (westonruter)

## Installation

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

To install as a Git submodule, consider [2.0.0-RC2-built](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-RC2-built).