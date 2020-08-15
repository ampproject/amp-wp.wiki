This is the first release candidate for v2.0. For an in-depth overview of the changes in v2.0 as a whole, please see the [v2.0.0-beta1 release notes](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta1) as well the [v2.0.0-beta2](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta2) and [v2.0.0-beta3](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta3) changelogs.

Since the third beta, an additional [4 issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av2.0+closed%3A2020-08-08T05%3A00%3A00Z..2020-08-14T20%3A30%3A00Z) have been closed and [12 pull requests](https://github.com/ampproject/amp-wp/pulls?q=milestone%3Av2.0+is%3Amerged+-label%3Adependencies+merged%3A2020-08-08T05%3A00%3A00Z..2020-08-14T20%3A30%3A00Z) have been merged. For what is left to do in this release, see the [2.0 milestone](https://github.com/ampproject/amp-wp/milestone/28).

Please [report](https://github.com/ampproject/amp-wp/issues/new/choose) any [issues](https://github.com/ampproject/amp-wp/issues) you encounter while testing! **The scheduled release date for v2.0.0 final is August ~18th~ _25th_.**

The key highlighted features in this release include:

## Changelog

### Reader Mode

* Fall back to using Legacy theme if theme chosen for Reader mode was deleted. Show warning on AMP Settings screen and Themes screen. https://github.com/ampproject/amp-wp/issues/5136, https://github.com/ampproject/amp-wp/pull/5159
* Ensure that a chosen Reader theme which was made available via the `amp_reader_themes` filter will continue to appear in the list of Reader themes (and be selected) even when this filter is removed. Add placeholder icons when no theme screenshots are available, and use the theme's own screenshot for Reader mode mobile preview if no other screenshot is available. https://github.com/ampproject/amp-wp/issues/5070, https://github.com/ampproject/amp-wp/pull/5159
* Switch to AMP Legacy theme if the previously selected Reader theme is now the active theme for the site. https://github.com/ampproject/amp-wp/issues/5102, https://github.com/ampproject/amp-wp/pull/5170
* Use UI font for mobile version switcher link in legacy Reader template. https://github.com/ampproject/amp-wp/pull/5194

### Settings Screen and Onboarding Wizard

* Move analytics settings from separate page into "Advanced" section of AMP settings page. https://github.com/ampproject/amp-wp/issues/5013, https://github.com/ampproject/amp-wp/pull/5155
* Fix possible JS error raised for `themes.find` not being a function. Improve handling of polyfilled assets (and improve handling of Reader themes data). https://github.com/ampproject/amp-wp/issues/5147, https://github.com/ampproject/amp-wp/pull/5164
* Improve font sizes in onboarding wizard and settings screen and make a slew of other improvements that tighten up the UI. https://github.com/ampproject/amp-wp/pull/5192
* Update copy of onboarding flow last step. https://github.com/ampproject/amp-wp/issues/5148, https://github.com/ampproject/amp-wp/pull/5149
* Improve styling of Plugin Suppression UI. https://github.com/ampproject/amp-wp/issues/5145, https://github.com/ampproject/amp-wp/pull/5158
* Close output buffer in addition to cleaning after calling fs_connect. https://github.com/ampproject/amp-wp/pull/5151

### Initialization

* Move `amp_is_enabled` filter to apply in `amp_bootstrap_plugin()` so that plugins can short-circuit all services from initializing. 👉 Please note that adding this filter now must be done before the `plugins_loaded` action! This is a backwards-incompatible change. Previously the filter was applied at `after_setup_theme`, and `_doing_it_wrong()` will now fire if a filter tries to disable AMP too late. https://github.com/ampproject/amp-wp/issues/5152, https://github.com/ampproject/amp-wp/pull/5153
* Prevent finishing template rendering initialization if not on frontend. https://github.com/ampproject/amp-wp/pull/5197

### Validation

* Allow boolean attributes to repeat attribute name as attribute value (e.g. `disabled="disabled"`). https://github.com/ampproject/amp-wp/issues/5156, https://github.com/ampproject/amp-wp/pull/5157
* Prevent scoping total error index count in admin menu. https://github.com/ampproject/amp-wp/pull/5144

### Developer Tools

* Delete parsed stylesheets from `amp_validated_url` posts once they become stale (older than 1 week). This reduces a lot of database storage. Restoring stylesheet information for a validated URL can be done by just re-checking the URL. https://github.com/ampproject/amp-wp/issues/5132, https://github.com/ampproject/amp-wp/pull/5150
* Indicate reviewed status when viewing an individual validation error. https://github.com/ampproject/amp-wp/issues/4805, https://github.com/ampproject/amp-wp/pull/5196
* Ensure paired browsing `template_include` filter overrides other filters. https://github.com/ampproject/amp-wp/pull/5198

### Routing

* Rename `is_amp_available()` to `amp_is_available()`. https://github.com/ampproject/amp-wp/issues/5165, https://github.com/ampproject/amp-wp/pull/5195

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera) (schlessera), [Alberto Medina](https://github.com/amedina) (amedina), [John Watkins](https://github.com/johnwatkins0) (johnwatkins0), [Joshua Wold](https://github.com/jwold) (jwold), [Kasper Myram](https://github.com/kmyram) (kmyram), [Paola Stoyanova](https://github.com/PaolaStoyanova) (PaolaStoyanova), [Pierre Gordon](https://github.com/pierlon) (pierlon), [Piotr Delawski](https://github.com/delawski) (delawski), [Weston Ruter](https://github.com/westonruter) (westonruter)

## Installation

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.0.0-beta3-built](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta3-built).-->
