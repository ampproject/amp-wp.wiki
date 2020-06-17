This is the first release candidate for v1.5.4. For the full list of changes in this release, please see the [1.5 milestone](https://github.com/ampproject/amp-wp/milestone/38?closed=1), with [24 issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av1.5.4) and [33 pull requests](https://github.com/ampproject/amp-wp/pulls?q=milestone%3Av1.5.4). Please [report](https://github.com/ampproject/amp-wp/issues/new/choose) any [issues](https://github.com/ampproject/amp-wp/issues) you encounter while testing!

## Changelog

### Optimizer

* 🚀 Discontinue disabling Optimizer SSR when `WP_DEBUG` is enabled. https://github.com/ampproject/amp-wp/issues/4667, https://github.com/ampproject/amp-wp/pull/4669
* ✨ Base64-encode the server-side rendered sizer SVG images to prevent corruption by caching/optimization plugins. https://github.com/ampproject/amp-wp/issues/4491, https://github.com/ampproject/amp-wp/pull/4862
* ⏪ Revert converting decimal image sizes to integers for sizer SVG generation since has landed in the AMP validator upstream. https://github.com/ampproject/amp-wp/issues/4863, https://github.com/ampproject/amp-wp/pull/4864
* ✨ Tweak Optimizer interfaces for consistency. https://github.com/ampproject/amp-wp/issues/4612, https://github.com/ampproject/amp-wp/pull/4614
* 📖 Add paragraph about server-side rendering to README. https://github.com/ampproject/amp-wp/pull/4841

### Embeds

* 🐛 Extend WordPress.tv embed handler to also handle VideoPress so as to avoid validation error when embedding. https://github.com/ampproject/amp-wp/issues/4754, https://github.com/ampproject/amp-wp/pull/4755
* 🐛 Omit non-standard `type` attribute during `amp-iframe` normalization when `text/html` to prevent Amazon Kindle block from producing validation error. https://github.com/ampproject/amp-wp/issues/4758, https://github.com/ampproject/amp-wp/pull/4759
* 🐛 Remove the `wp-has-aspect-ratio` class from block embeds to fix extra space on top in Gutenberg 8.2+. https://github.com/ampproject/amp-wp/issues/4810, https://github.com/ampproject/amp-wp/pull/4813
* 🐛 Use responsive layout for blocks with `alignwide` class so that wide width alignment of iframe-containing blocks is respected. https://github.com/ampproject/amp-wp/issues/4692, https://github.com/ampproject/amp-wp/pull/4693

### Editor

* 🐛 Fix rendering of AMP Preview button tooltip in editor. https://github.com/ampproject/amp-wp/issues/4590, https://github.com/ampproject/amp-wp/pull/4601
* 🐛 Fix post preview in Reader mode for already-published posts. https://github.com/ampproject/amp-wp/issues/4656, https://github.com/ampproject/amp-wp/pull/4665

### Site Health

* ✨ Suppress Site Health ICU test if site or home URL is not an IDN since not relevant. https://github.com/ampproject/amp-wp/issues/4616, https://github.com/ampproject/amp-wp/pull/4698
* 🐛 Prevent printing Site Health styles for re-enabling transient caching on every admin page. https://github.com/ampproject/amp-wp/issues/4643, https://github.com/ampproject/amp-wp/pull/4861

### Schema.org Metadata

* ✨ Make `CollectionPage` the default Schema.org JSON+LD metadata `@type` for archive queries. https://github.com/ampproject/amp-wp/issues/4666, https://github.com/ampproject/amp-wp/pull/4680
* 🐛 Prevent output of Schema.org metadata JSON script if empty array. https://github.com/ampproject/amp-wp/issues/4783, https://github.com/ampproject/amp-wp/pull/4860

### Validation

* ✨ Strip leading BOM and whitespace and trailing HTML comment before parsing validation response JSON. https://github.com/ampproject/amp-wp/issues/4678, https://github.com/ampproject/amp-wp/pull/4679, https://github.com/ampproject/amp-wp/pull/4683

### CSS

* 🐛 Fix merging of viewport CSS at-rules nested in other rules, fixing an invalid property validation error for the `meta` viewport tag. https://github.com/ampproject/amp-wp/issues/4722, https://github.com/ampproject/amp-wp/pull/4866

### AMP Spec

* 🐛 Pin `amp-experiment` to v0.1 since v1.0 is itself still experimental. https://github.com/ampproject/amp-wp/issues/4628, https://github.com/ampproject/amp-wp/pull/4690

### Infrastructure and Testing

* 🏗 Add GitHub actions to automatically create ZIP build artifacts for pushes to branches and PRs. https://github.com/ampproject/amp-wp/issues/4766, https://github.com/ampproject/amp-wp/issues/4830, https://github.com/ampproject/amp-wp/pull/4832, https://github.com/ampproject/amp-wp/pull/4835, https://github.com/ampproject/amp-wp/pull/4839, https://github.com/ampproject/amp-wp/pull/4836, https://github.com/ampproject/amp-wp/pull/4834, https://github.com/ampproject/amp-wp/pull/4769
* 🏗 Raise PHPStan level for the `amp/common` package to 4, and overall improve PHPStan static analysis. https://github.com/ampproject/amp-wp/issues/4379, https://github.com/ampproject/amp-wp/pull/4686, https://github.com/ampproject/amp-wp/issues/4865, https://github.com/ampproject/amp-wp/pull/4867
* 🏗 Improve testing infrastructure. https://github.com/ampproject/amp-wp/issues/4824, https://github.com/ampproject/amp-wp/pull/4825, https://github.com/ampproject/amp-wp/issues/4654, https://github.com/ampproject/amp-wp/pull/4662, https://github.com/ampproject/amp-wp/issues/4641, https://github.com/ampproject/amp-wp/pull/4642, https://github.com/ampproject/amp-wp/pull/4868

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Adam Silverstein](https://github.com/adamsilverstein) (adamsilverstein), [Alain Schlesser](https://github.com/schlessera) (schlessera), [Alberto Medina](https://github.com/amedina) (amedina), [Deepak Lalwani](https://github.com/deepaklalwani97) (deepaklalwani97), [Kasper Myram](https://github.com/kmyram) (kmyram), [ktmn](https://github.com/ktmn), [Laurel Fulford](https://github.com/laurelfulford) (laurelfulford), [Pierre Gordon](https://github.com/pierlon) (pierlon), [Renee Johnson](https://github.com/ernee) (ernee), [Ryan Kienstra](https://github.com/kienstra) (kienstra), [Sebastian Benz](https://github.com/sebastianbenz) (sebastianbenz), [Towhidul Islam Chowdhury](https://github.com/itowhid06) (itowhid06), [Weston Ruter](https://github.com/westonruter) (westonruter), and [Yosu Cadilla](https://github.com/YosuCadilla) (YosuCadilla)

## Installation

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

To install as a Git submodule, consider [1.5.4-RC1-built](https://github.com/ampproject/amp-wp/releases/tag/1.5.4-RC1-built).
