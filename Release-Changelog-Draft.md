# 2.0.11

A couple months after the [2.0.10](https://github.com/ampproject/amp-wp/releases/tag/2.0.10) release, this 2.0.11 release includes a few fixes, enhancements, and improved compatibility with WordPress 5.7. See [milestone](https://github.com/ampproject/amp-wp/milestone/51?closed=1) with [22 issues/PRs](https://github.com/ampproject/amp-wp/issues?q=+milestone%3Av2.0.11), and [full diff](https://github.com/ampproject/amp-wp/compare/2.0.10...2.0.11).

## Changelog

* Normalize string and number literals in script text contents for validation errors. This prevents scripts containing nonces, random numbers, and other variable content from continually generating never-before-seen validation errors. https://github.com/ampproject/amp-wp/issues/4753, https://github.com/ampproject/amp-wp/pull/5836
* Use `wp_robots()` instead of the now-deprecated `noindex()` in WP 5.7. https://github.com/ampproject/amp-wp/pull/5793
* Prevent fatal error when invoking `MonitorCssTransientCaching::process()` during WP Cron. https://github.com/ampproject/amp-wp/issues/5838, https://github.com/ampproject/amp-wp/pull/5841, https://github.com/ampproject/amp-wp/pull/5842
* Fix `test_decorate_shortcode_and_filter_source` in WP 5.7-alpha after HTTPS migration commit. https://github.com/ampproject/amp-wp/pull/5837
* Eliminate use of Travis on 2.0 branch in favor of GHA for testing. https://github.com/ampproject/amp-wp/pull/5851
* Harden `AMP_Post_Type_Support::get_support_errors()` to account for case where invalid post is supplied. https://github.com/ampproject/amp-wp/pull/5871
* Prevent possible PHP Notice from occuring when global `$post` is null when editing a post. https://github.com/ampproject/amp-wp/pull/5958
* Add support and review links to plugin row meta. https://github.com/ampproject/amp-wp/issues/5893, https://github.com/ampproject/amp-wp/pull/5924, https://github.com/ampproject/amp-wp/pull/5959
* Ensure `object-fit`, `object-position`, and `layout=fill` are set on Cover Block's image/video background, ensuring blocks created in WordPress 5.7 get handled correctly; omit `playsinline` attribute in video sanitizer (since handled by `amp-video`). https://github.com/ampproject/amp-wp/issues/5914, https://github.com/ampproject/amp-wp/pull/5927
* Prevent Close button on Onboarding Wizard from causing re-auth loop when referrer is login page. https://github.com/ampproject/amp-wp/issues/5925, https://github.com/ampproject/amp-wp/pull/5932
* Utilize `wp_print_inline_script_tag()` to print mobile redirection script so that the `wp_inline_script_attributes` filter can be used to add additional attributes (to prevent optimization plugins from mutating, for example). https://github.com/ampproject/amp-wp/issues/5942, https://github.com/ampproject/amp-wp/pull/5945
* Make `AMP_DOM_Utils` non-internal since useful for devs and already in third party use. https://github.com/ampproject/amp-wp/pull/5902
* Sanitize keys in `Server-Timing` instead of escaping with slashes. https://github.com/ampproject/amp-wp/pull/5941
* Fix production build for CI on 2.0 branch. https://github.com/ampproject/amp-wp/pull/5956

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

Alain Schlesser (@schlessera), Alberto Medina (@amedina), Erwin Bantilan (@bantilan), James G (@jamesozzie), Jono Alderson (@jono-alderson), Joshua Wold (@jwold), Kasper Myram (@kmyram), Milind More (@milindmore22), Pierre Gordon (@pierlon), Ryan Smith (@rsmith4321), Weston Ruter (@westonruter)

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.0.11-built](https://github.com/ampproject/amp-wp/releases/tag/2.0.11-built).-->
