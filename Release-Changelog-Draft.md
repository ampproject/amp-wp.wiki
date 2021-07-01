# 2.1.3

This 2.1.3 release follows up on [2.1.2](https://github.com/ampproject/amp-wp/releases/tag/2.1.2) from 10 days ago, fixing bugs reported by a few users and making a couple enhancements.

For the full list of issues and pull requests in this release, please see the [2.1.3 milestone](https://github.com/ampproject/amp-wp/milestone/54?closed=1) with [3 closed issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av2.1.3+is%3Aclosed) and [12 merged pull requests](https://github.com/ampproject/amp-wp/pulls?q=is%3Apr+milestone%3Av2.1.3+is%3Amerged). See [full diff of changes](https://github.com/ampproject/amp-wp/compare/2.1.2...2.1.3).

## Changelog

- Ensure first entry content in DetermineHeroImages matches amp-wp-article-content in legacy Reader templates. (#6440)
- Update hero image handling to remove max count. (#6435)
- Fix test_get_mu_plugins_data for WP 5.8. (#6434)
- Update amphtml spec to 2106240350000. (#6425)
- Update amp-toolbox-php to 0.6.0 (almost) and update error page to support fatal errors (in PHP 7+). (#6421)
- Validation issue from AMP plugin on WordPress nightly. (#6416, #6419)
- Ensure site icon in legacy template is identified as a hero image. (#6403)
- Update class name used to display a pending state when retrieving validation counts. (#6398)
- [2.1] Update codecov GitHub Action. (#6397)
- Check for `conflicts.user` property before rendering list item. (#6396)
- Paired AMP URLs for comment pages result in 404s when Legacy Reader paired URL structure is selected. (#6355, #6389)
- Entity(s) causing path suffix conflicts are not indicated. (#6339, #6374)
- Update means of determining bento support for component. (#6373)
- Fix `test_amp_get_schemaorg_metadata` and `test_wrap_widget_callbacks` in Gutenberg v10.8 and WP 5.8. (#6366)
- Settings screen lacks JS error handling. (#6230, #6320)
- Wrong usage of mysql2date to generate datePublished and dateModified, bug in time offsets. (#6316, #6318)
- Incorrect use of _n() in /src/admin/site-health.php. (#6305, #6306)
- Update AMP spec to 1d3757a07f. (#6303)

## Props

Alain Schlesser (@schlessera), Dhaval Parekh (@dhaval-parekh), Evan Mattson (@aaemnnosttv), Francesco (@DrLightman), Joshua Wold (@jwold), Pascal Birchler (@swissspidy), Pierre Gordon (@pierlon), Piotr Delawski (@delawski), Tor-Björn Fjellner (@tobifjellner), Weston Ruter (@westonruter)

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.1.3-built](https://github.com/ampproject/amp-wp/releases/tag/2.1.3-built).-->