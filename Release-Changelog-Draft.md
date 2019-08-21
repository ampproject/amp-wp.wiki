# v1.2.1

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

For the full list of issues and pull requests in this release, please see the [1.2 milestone](https://github.com/ampproject/amp-wp/milestone/19?closed=1), with nearly 275 issues and pull requests (and [500+ commits](https://github.com/ampproject/amp-wp/compare/1.2.0...1.2.1)). 

The major highlights in this release include:

## AMP Stories

See the [119+ issues and pull requests](https://github.com/ampproject/amp-wp/issues?q=milestone%3Av1.2.1+is%3Aclosed+label%3A%22AMP+Stories%22) in this release for stories. To summarize the story editor changes in this release:

* Added a new option to [export a story](https://amp-wp.org/documentation/amp-stories/exporting-stories/) as a portable ZIP archive.
* The editor now ensures that only media files with the correct mime types can be uploaded.
* Added an option to turn off captions for videos.
* Internationalization improvements to make translation easier.
* Various styling improvements in the editor UI.
* Improved UX of the template inserter.
* Fixed an edge case in the Latest Stories block.
* Various fixes around block resizing and font size calculations.
* Fixed an issue where HTML was erroneously stripped for users with Author role.
* Automatic extraction of poster images when uploading videos. https://github.com/ampproject/amp-wp/issues/903
* Improved styling and positioning of the Call to Action block. https://github.com/ampproject/amp-wp/issues/2706
* Improve compatibility with Gutenberg 6.3.0. https://github.com/ampproject/amp-wp/pull/2919, https://github.com/ampproject/amp-wp/pull/3020
* Ensure additional story images and fallback publisher image are included in schema.org metadata. https://github.com/ampproject/amp-wp/pull/2930
* Improved usability of reordering elements in the layers panel. https://github.com/ampproject/amp-wp/pull/2920
* New "snapping" feature that makes it easy to nicely rotate elements. https://github.com/ampproject/amp-wp/pull/2967
* Add inline text color support (flat text background scrim). https://github.com/ampproject/amp-wp/pull/3033
* Require double click (or just two clicks) for editing. https://github.com/ampproject/amp-wp/pull/2863
* Improve story page background media with image srcset, reduced image size, and a11y text. https://github.com/ampproject/amp-wp/pull/3006

This release's focus was on further improving the AMP Stories experience and fixing the most pressing issues that came up since 1.2.0.

As a reminder, you will need the latest version of the [Gutenberg plugin](https://wordpress.org/plugins/gutenberg/) installed (v5.8+ specifically) to use AMP Stories, since the AMP Stories editor uses bleeding-edge features of WordPress's block editor which are not yet in a WordPress core release.

## Website Mode Updates

There are also [72+ issues and pull requests](https://github.com/ampproject/amp-wp/issues?q=milestone%3Av1.2.1+is%3Aclosed+-label%3A%22AMP+Stories%22+-involves%3Arenovate-bot) that have been closed for the website experience.

### Embeds

* Improve Soundcloud embeds to support playlists, improve layout, and add a fallback. https://github.com/ampproject/amp-wp/issues/2715
* Improve support for Facebook widget layout. https://github.com/ampproject/amp-wp/pull/2776
* Add missing `alt` attribute to `amp-img` elements in carousel generated via gallery shortcode. https://github.com/ampproject/amp-wp/issues/2848
* Improve sizing of differently shaped images in a gallery carousel. https://github.com/ampproject/amp-wp/pull/2864

### CSS Handling

* Prevent tree-shaking dynamic class names for `amp-date-picker`. https://github.com/ampproject/amp-wp/issues/2658
* Fix conversion of CSS selectors when HTML tag maps to multiple AMP tags. Fixes center-aligned animated GIFs appearing stretched. https://github.com/ampproject/amp-wp/pull/2973

### Developer Improvements

* Fixes compatibility with other plugins and older WordPress installations by correcting the polyfills for WordPress 4.9. https://github.com/ampproject/amp-wp/issues/2679
* Added a new `amp_post_template_body_open` hook to the Reader mode template. https://github.com/ampproject/amp-wp/pull/1143

### Validation Changes

* Guard against infinite recursion when matching a theme source. https://github.com/ampproject/amp-wp/issues/2547
* Prevent errors around handling validation of widgets. https://github.com/ampproject/amp-wp/issues/2698
* Improve handling of iframes. https://github.com/ampproject/amp-wp/pull/2712
* Updated the amphtml validator spec to v1907301630320, along with responsive `amp-soundcloud` embeds. https://github.com/ampproject/amp-wp/pull/3003
* Fix handling of `child_tag_name_oneof` constraint in tag spec, which fixes issues with `nav` elements in `amp-sidebar`. https://github.com/ampproject/amp-wp/pull/2926

### Themes and Templates

* Fixes a regression with using Reader mode in combination with an AMP-compatible theme. https://github.com/ampproject/amp-wp/issues/2753
* Improved featured image handling and cropping. https://github.com/ampproject/amp-wp/pull/2711
* Add support for looping video headers. https://github.com/ampproject/amp-wp/pull/2642

### Infrastructure, Technical Debt, and Code Cleanup

* Made sure the main plugin file is still parseable on PHP 5.2+. https://github.com/ampproject/amp-wp/pull/2766
* Major code readability and maintainability improvements. https://github.com/ampproject/amp-wp/pull/2493
* Converted all of the PHP source code to use short array syntax. https://github.com/ampproject/amp-wp/pull/2767
* Add webpackbar plugin to have nicer output. https://github.com/ampproject/amp-wp/pull/2814 https://github.com/ampproject/amp-wp/pull/2818
* Begin with some E2E Tests. https://github.com/ampproject/amp-wp/pull/2708
* Normalize amp-bind syntax to non-bracketed `data-amp-bind-*` attributes. https://github.com/ampproject/amp-wp/pull/2974
* Improve RTL support on both the frontend and backend. https://github.com/ampproject/amp-wp/pull/2977 https://github.com/ampproject/amp-wp/pull/2972
* Always hide AMP admin menu item and compatibility tool menu items for non-admins role. https://github.com/ampproject/amp-wp/pull/3005

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alberto Medina](https://github.com/amedina),
[Birgit Pauli-Haack](https://github.com/bph),
[Cathi Bosco](https://github.com/cathibosco),
[Chris Christoff](https://github.com/chriscct7),
[Claudio Sossi](https://github.com/csossi),
[Daniele Scasciafratte](https://github.com/Mte90),
[Dawid Młynarz](https://github.com/dawidmlynarz),
[Derek Herman](https://github.com/valendesigns),
[Dhruva Gupta](https://github.com/dhruva205),
[Felix Arntz](https://github.com/felixarntz),
[Jackie D'Elia](https://github.com/jdelia),
[Jefferson Rabb](https://github.com/jeffersonrabb),
[Jory Hogeveen](https://github.com/JoryHogeveen),
[maciejmackowiak](https://github.com/maciejmackowiak),
[Mackenzie Hartung](https://github.com/MackenzieHartung),
[Miina Sikk](https://github.com/miina),
[Mika Epstein](https://github.com/Ipstenu),
[Mike Crantea](https://github.com/mehigh),
[PatOnTheBack](https://github.com/PatOnTheBack),
[Pascal Birchler](https://github.com/swissspidy),
[Ryan Kienstra](https://github.com/kienstra),
[Thierry Muller](https://github.com/ThierryA),
[Vinay Mahagaokar](https://github.com/vinaymahag),
[Vincent Koc](https://github.com/koconder),
and [Weston Ruter](https://github.com/westonruter).

<!--To install as a Git submodule, consider [1.2.1-built](https://github.com/ampproject/amp-wp/releases/tag/1.2.1-built).-->