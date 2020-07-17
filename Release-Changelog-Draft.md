This is the first beta release for v1.6, a major release. For the full list of changes in this release, please see the [1.6 milestone](https://github.com/ampproject/amp-wp/milestone/28?closed=1), with [93 closed issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av1.6+closed%3A%3C2020-07-17T06%3A00%3A00Z) and [92 merged pull requests](https://github.com/ampproject/amp-wp/pulls?q=milestone%3Av1.6+is%3Amerged+-label%3Adependencies+merged%3A%3C2020-07-17T06%3A00%3A00Z) (so far). Please [report](https://github.com/ampproject/amp-wp/issues/new/choose) any [issues](https://github.com/ampproject/amp-wp/issues) you encounter while testing!

## Changelog

### Reader Themes

* 

### Onboarding Wizard

* Upon activating the AMP plugin, a banner is displayed on the plugins screen prompting the user to go through an onboarding wizard that guides the user through how to configure the plugin. Users are asked whether they have technical experience, and then what template mode is likely best for the user considering their experience and the active theme. When selecting Reader mode, a collection of themes are then presented for serving AMP pages. A summary screen then confirms to the user how the plugin is configured, and if in Transitional or Reader mode, they can decide whether or not they want to redirect mobile visitors to the AMP version if available. Lastly, on the final screen the AMP version of the site is presented in an iframe with links for them to browser around the site or enter the Customizer to make changes to the design. https://github.com/ampproject/amp-wp/issues/1288

### Settings Screen

*

### Template Availability 

* Discontinue referring to the `amp` theme support `supported_templates` arg (and `amp_supportable_templates` filter) to force AMP to be enabled for `all` templates or for select templates. This flag is largely obsolete, as its only purpose now is to figure the initial behavior of the plugin once activated in that it can specify that all templates should have AMP enabled or rather a certain subset of templates should be supported. Once activated, the user can now override the enabled templates based on the site's needs. https://github.com/ampproject/amp-wp/issues/2724, https://github.com/ampproject/amp-wp/pull/5010
* Similarly to the supported templates and `amp` theme support, post types now no longer depend on `amp` post type support to be added to be served as AMP. The post type support's sole purpose is just to ensure AMP is enabled by default for a post type. After plugin activation, regardless of whether `amp` support has been registered for a post type programmatically, the user can decide which post types should be enabled for AMP. https://github.com/ampproject/amp-wp/pull/5010
* When theme declares `amp` theme support, default to `paired` being `true` meaning that the theme works in Transitional mode or for templates to have AMP turned off. This is practically how almost any theme has to be written, and thus the `paired` flag is largely meaningless. Supplying `paired` as `false` is an indication the theme prefers Standard mode, but with Bento AMP this will become less relevant. https://github.com/ampproject/amp-wp/issues/2724, https://github.com/ampproject/amp-wp/pull/5010 

### Optimizer

* 

### Embeds

* 

### Editor

* Removed the notice about AMP not being available when editing a post if the user does not have the capability to enable AMP for the post. When shown to admins, notice is shown as info rather than warning. https://github.com/ampproject/amp-wp/issues/1864, https://github.com/ampproject/amp-wp/issues/4593, https://github.com/ampproject/amp-wp/pull/5010

### Site Health

* 

### Schema.org Metadata

* 

### Validation

* 

### CSS

* 

### AMP Spec

* 

### Infrastructure and Testing

* Renamed `phpcs.xml` to `.phpcs.xml.dist` and `phpunit.xml` to `phpunit.xml.dist`. https://github.com/ampproject/amp-wp/issues/1324, https://github.com/ampproject/amp-wp/pull/4844

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alain Schlesser](https://github.com/schlessera) (schlessera), [Alberto Medina](https://github.com/amedina) (amedina), [Hans Schuijff](https://github.com/hansschuijff) (hansschuijff), [John Watkins](https://github.com/johnwatkins0) (johnwatkins0), [Joshua Wold](https://github.com/jwold) (jwold), [Kasper Myram](https://github.com/kmyram) (kmyram), [Pascal Birchler](https://github.com/swissspidy) (swissspidy), [Pierre Gordon](https://github.com/pierlon) (pierlon), [Renee Johnson](https://github.com/ernee) (ernee), [Weston Ruter](https://github.com/westonruter) (westonruter)

## Installation

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [1.6.0-beta1-built](https://github.com/ampproject/amp-wp/releases/tag/1.6.0-beta1-built).-->
