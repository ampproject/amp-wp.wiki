## 2.4.2

For the full list of issues and pull requests in this release, please see the [2.4.2 milestone](https://github.com/ampproject/amp-wp/milestone/65?closed=1) with [8 closed issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av2.4.2+is%3Aclosed+) and [13 merged pull requests](https://github.com/ampproject/amp-wp/pulls?q=is%3Apr+milestone%3Av2.4.2+is%3Amerged+-label%3Adependencies) (minus [dependency updates](https://github.com/ampproject/amp-wp/pulls?q=is%3Apr+milestone%3Av2.4.2+is%3Amerged+label%3Adependencies)).

## Changelog

### Reader Mode

* Update legacy theme styles to add responsiveness to featured image. (#7560, #7550)
* Update `ReaderThemeSupportFeatures::theme_has_theme_json()` with latest changes. (#7582, #7583)

### Analytics and Ecosystem

* Update Google Analytics analytics vendor. (#7580, #7567)
* Update ecosystem files. (#7581)

### Development

* Remove WP_DEBUG from local-env until WP 6.3 is released. (#7591)
* Bump phpVersion from 7.4 to 8.0 in .wp-env.json. (#7516, #7517)
* Fix invalid URL protocol for local development. (#7508, #5402)

### Testing

* Fix test regression due to GB update. (#7588)
* Fix test:php commands. (#7589, #7590)

### Dependencies

* Update dependabot config to group `@wordpress/*` package updates. (#7579, #7576)
* Update dependabot to run monthly instead of weekly. (#7536)
* Upgrade outdated packages; bump React to v18. (#7548)
* Remove auto-merge workflow. (#7562)

## Props

Andre Esteves Perrone (@artneo7), David Vallejo (@thyngster), Lovekesh Kumar (@thelovekesh), Maitreyie Chavan (@maitreyie-chavan), Milind More (@milindmore22), Pooja Killekar (@pooja-muchandikar), Weston Ruter (@westonruter)

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.4.2-built](https://github.com/ampproject/amp-wp/releases/tag/2.4.2-built).-->
