This is the third beta pre-release for v2.0. For an in-depth overview of the changes in v2.0 as a whole, please see the [v2.0.0-beta1 release notes](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta1) as well the notes for [v2.0.0-beta2](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta2).

Since the second beta, an additional [13 issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av2.0+closed%3A2020-08-01T03%3A30%3A00Z..2020-08-08T05%3A00%3A00Z) have been closed and [17 pull requests](https://github.com/ampproject/amp-wp/pulls?q=milestone%3Av2.0+is%3Amerged+-label%3Adependencies+merged%3A2020-08-01T03%3A30%3A00Z..2020-08-08T05%3A00%3A00Z) have been merged. For what is left to do in this release, see the [2.0 milestone](https://github.com/ampproject/amp-wp/milestone/28).

Please [report](https://github.com/ampproject/amp-wp/issues/new/choose) any [issues](https://github.com/ampproject/amp-wp/issues) you encounter while testing! **The scheduled release date for v2.0.0 final is August 18th.**

The key highlighted features in this release include:

## Changelog

### Reader Mode

* Introduce ability to copy theme-specific settings (including logo, header, background image, colors, custom CSS, nav menu location assignments, etc.) from the Active theme to the Reader theme in the AMP Customizer. The functionality allows importing a subset of the settings from the Active theme. The imported settings are applied in the Customizer preview to ensure the modifications are appropriate prior to publishing them. Whenever subsequent changes are made to these settings in the Active theme the import mechanism is enabled to allow the updated settings to be imported to the Reader theme. https://github.com/ampproject/amp-wp/issues/5039, https://github.com/ampproject/amp-wp/issues/5137, https://github.com/ampproject/amp-wp/pull/5041
* Allow using child theme of selected Reader theme as the primary active theme. https://github.com/ampproject/amp-wp/issues/5077, https://github.com/ampproject/amp-wp/pull/5080
* Ensure that the “Leave a Comment” link in Legacy Reader mode will direct users to to non-AMP version if mobile redirection is enabled. https://github.com/ampproject/amp-wp/issues/4968, https://github.com/ampproject/amp-wp/pull/5088
* Disable CSS tree shaking and CSS limit in Customizer preview. This applies to Standard mode and in the AMP Customizer for Reader mode. https://github.com/ampproject/amp-wp/issues/5104, https://github.com/ampproject/amp-wp/pull/5105
* Keep non-AMP Customizer link referencing the currently-previewed URL. https://github.com/ampproject/amp-wp/pull/5107
* Improve presentation of selected AMP Reader theme on the Themes screen, showing it as active alongside the Active theme. Prevent accidental deletion of the selected Reader theme. https://github.com/ampproject/amp-wp/pull/5076

### Settings Screen and Onboarding Wizard

* Make template mode and reader theme sections more compact. Use drawers for template modes and Reader themes. Display Reader themes in carousel on settings screen. Eliminate top-level Advanced drawer in favor of an Advanced heading. https://github.com/ampproject/amp-wp/issues/5017, https://github.com/ampproject/amp-wp/pull/5067
* Direct users who select a Reader theme in the onboarding wizard to finish their journey in the AMP Customizer so that the relevant settings can be imported from the active theme. https://github.com/ampproject/amp-wp/issues/5045, https://github.com/ampproject/amp-wp/pull/5092
* Dynamically add the "Theme Selection" step in the onboarding wizard if Reader mode is selected. https://github.com/ampproject/amp-wp/issues/5086, https://github.com/ampproject/amp-wp/pull/5123
* Update onboarding wizard stepper design elements. https://github.com/ampproject/amp-wp/issues/5127, https://github.com/ampproject/amp-wp/pull/5128
* Improve copy on settings screen and onboarding wizard. https://github.com/ampproject/amp-wp/issues/4684, https://github.com/ampproject/amp-wp/issues/4871, https://github.com/ampproject/amp-wp/pull/5116, https://github.com/ampproject/amp-wp/issues/5124, https://github.com/ampproject/amp-wp/pull/5125
* Tighten up the overall design of the onboarding wizard. https://github.com/ampproject/amp-wp/issues/5082, https://github.com/ampproject/amp-wp/pull/5092
* Prevent non-installable Reader theme from incorrectly being listed as available. https://github.com/ampproject/amp-wp/issues/5048, https://github.com/ampproject/amp-wp/pull/5139
* Add REST preloading for settings screen and wizard, reducing the load time for accessing these screens. https://github.com/ampproject/amp-wp/issues/5114, https://github.com/ampproject/amp-wp/pull/5118
* Eliminate obsolete re-validation when switching template modes. https://github.com/ampproject/amp-wp/pull/5100
* Compress reader mode theme screenshots. https://github.com/ampproject/amp-wp/pull/5071
* Ensure settings screen and onboarding wizard can be updated on readonly filesystems. https://github.com/ampproject/amp-wp/pull/5142, https://github.com/ampproject/amp-wp/pull/5143

### Plugin Suppression

* Allow any active plugin to be suppressed instead of only those which have introduced validation issues. This ensures that the Plugin Suppression section appears consistently on the settings screen, and users will be able to suppress plugins even when Developer Tools are turned off. Also improve the design of the plugins table. https://github.com/ampproject/amp-wp/issues/5126, https://github.com/ampproject/amp-wp/pull/5133

### Embeds

* Prevent `gallery` shortcodes form unexpectedly showing as carousels by default in Transitional/Standard mode (and when a Reader theme is selected). Allow gallery carousel to be turned off in legacy Reader mode, where it remains enabled by default. Prevent block validation errors from occurring when deactivating AMP plugin. Fix captions in carousel which contain markup. https://github.com/ampproject/amp-wp/issues/4774, https://github.com/ampproject/amp-wp/pull/4775
* Remove obsolete Vine and Hulu embed handlers. https://github.com/ampproject/amp-wp/issues/4673, https://github.com/ampproject/amp-wp/issues/5072, https://github.com/ampproject/amp-wp/pull/5073
* Add missing context element for XPath when processing video shortcodes in Text widgets. https://github.com/ampproject/amp-wp/issues/5066, https://github.com/ampproject/amp-wp/pull/5074
* Fix TikTok test. https://github.com/ampproject/amp-wp/pull/5094

### CSS

* Update PHP-CSS-Parser library to prevent `var()` functions inside of `rgba()` from being dropped. https://github.com/ampproject/amp-wp/issues/5023, https://github.com/ampproject/amp-wp/pull/5081

### Schema.org Metadata

* Supply `ImageObject` type for `publisher.logo` in Schema.org metadata as opposed to a bare URL string. https://github.com/ampproject/amp-wp/pull/5121

### Parsing

* Ensure emoji AMP attribute can be restored if non-space whitespace used between attributes. https://github.com/ampproject/amp-wp/pull/5098
* Restore `noscript` head elements immediately after parsing rather than at serialization to ensure that they are sanitized. https://github.com/ampproject/amp-wp/pull/5097

### Testing

* Add PHP Compatibility testing to external libraries and use PSR-12 as baseline standard. https://github.com/ampproject/amp-wp/issues/4655, https://github.com/ampproject/amp-wp/issues/5084, https://github.com/ampproject/amp-wp/pull/5085

### AMP Validator Spec Updates

* Update amphtml validator spec to commit 3aa007a (spec file rev 1060). https://github.com/ampproject/amp-wp/pull/5075

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera) (schlessera), [Alberto Medina](https://github.com/amedina) (amedina), [John Watkins](https://github.com/johnwatkins0) (johnwatkins0), [Joshua Wold](https://github.com/jwold) (jwold), [Kasper Myram](https://github.com/kmyram) (kmyram), [Pierre Gordon](https://github.com/pierlon) (pierlon), [Sjoerd Boerrigter](https://github.com/sboerrigter) (sboerrigter), [Weston Ruter](https://github.com/westonruter) (westonruter)

## Installation

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

To install as a Git submodule, consider [2.0.0-beta2-built](https://github.com/ampproject/amp-wp/releases/tag/2.0.0-beta2-built).
