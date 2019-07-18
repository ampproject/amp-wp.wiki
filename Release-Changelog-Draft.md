# v1.2.1-beta1

This is the first beta of version 1.2.1 of the AMP plugin.

For the full list of issues and pull requests in this release, please see the [1.2.1 milestone](https://github.com/ampproject/amp-wp/milestone/19?closed=1), with over 120 issues and pull requests. The major highlights in this release include:

## AMP Stories

To summarize the story editor changes in this release:

* Added a new option to [export a story](https://amp-wp.org/documentation/amp-stories/exporting-stories/) as a portable ZIP archive.
* The editor now ensures that only media files with the correct mime types can be uploaded.
* Added an option to turn off captions for videos.
* Internationalization improvements to make translation eaiser.
* Various styling improvements in the editor UI.
* Improved UX of the template inserter.
* Fixed an edge case in the Latest Stories block.
* Various fixes around block resizing and font size calculations.
* Fixed an issue where HTML was erroneously stripped for users with Author role.

This release's focus was on further improving the AMP Stories experience and fixing the most pressing issues that came up since 1.2.0.

See the [412+ issues and pull requests](https://github.com/ampproject/amp-wp/issues?q=milestone%3Av1.2+is%3Aclosed+label%3A%22AMP+Stories%22) in this release for stories.

## Website Mode Updates

There are also [55+ issues and pull requests](https://github.com/ampproject/amp-wp/issues?q=milestone%3Av1.2+is%3Aclosed+-label%3A%22AMP+Stories%22+-involves%3Arenovate-bot) that have been closed for the website experience.

### Embeds

* Improve Soundcloud embeds to support playlists, improve layout, and add a fallback. https://github.com/ampproject/amp-wp/issues/2715
* Improve support for Facebook widget layout. https://github.com/ampproject/amp-wp/pull/2776

### CSS Handling

* Prevent tree-shaking dynamic class names for `amp-date-picker`. https://github.com/ampproject/amp-wp/issues/2658
* Fix conversion of CSS selectors when HTML tag maps to multiple AMP tags. https://github.com/ampproject/amp-wp/issues/2792

### Developer Improvements

* Fixes compatibility with other plugins and older WordPress installations by correcting the polyfills for WordPress 4.9. https://github.com/ampproject/amp-wp/issues/2679
* Added a new `amp_post_template_body_open` hook to the Reader mode template. https://github.com/ampproject/amp-wp/pull/1143

### Validation Changes

* Guard against infinite recursion when matching a theme source. https://github.com/ampproject/amp-wp/issues/2547
* Prevent errors around handling validation of widgets. https://github.com/ampproject/amp-wp/issues/2698
* Improve handling of iframes. https://github.com/ampproject/amp-wp/pull/2712
* Update allowed tags/attributes from spec in amphtml 1907022322580. https://github.com/ampproject/amp-wp/pull/2816

### Themes and Templates

* Fixes a regression with using Reader mode in combination with an AMP-compatible theme. https://github.com/ampproject/amp-wp/issues/2753
* Improved featured image handling and cropping. https://github.com/ampproject/amp-wp/pull/2711
* Add support for looping video headers. https://github.com/ampproject/amp-wp/pull/2642
* Ensure AMP customizer gets initialized in Reader mode. https://github.com/ampproject/amp-wp/pull/2754

## Infrastructure, Technical Debt, and Code Cleanup

* Made sure the main plugin file is still parseable on PHP 5.2+. https://github.com/ampproject/amp-wp/pull/2766
* Major code readability and maintainability improvements. https://github.com/ampproject/amp-wp/pull/2493
* Converted all of the PHP source code to use short array syntax. https://github.com/ampproject/amp-wp/pull/2767
* Add webpackbar plugin to have nicer output. https://github.com/ampproject/amp-wp/pull/2814 https://github.com/ampproject/amp-wp/pull/2818
* Begin with some E2E Tests. https://github.com/ampproject/amp-wp/pull/2708

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

[Alberto Medina](https://github.com/amedina), [Cathi Bosco](https://github.com/cathibosco), [Claudio Sossi](https://github.com/csossi), [Dawid Młynarz](https://github.com/dawidmlynarz), [Mackenzie Hartung](https://github.com/MackenzieHartung), [Miina Sikk](https://github.com/miina), [Pascal Birchler](https://github.com/swissspidy), [Ryan Kienstra](https://github.com/kienstra), [Thierry Muller](https://github.com/ThierryA), and [Weston Ruter](https://github.com/westonruter).

<!--To install as a Git submodule, consider [1.2.1-beta1-built](https://github.com/ampproject/amp-wp/releases/tag/1.2.1-beta1-built).-->


----

# How to Prepare Changelog

List all pull requests in a given milestone, excluding those which have the `changelogged` label: https://github.com/ampproject/amp-wp/pulls?utf8=%E2%9C%93&q=is%3Apr+milestone%3Av1.1+is%3Aclosed+sort%3Acreated-asc+-label%3Achangelogged

Open the console and run this:

```js
copy( (function extractChangelog() {
    const rows = [];
    for ( const row of document.querySelectorAll( '.js-issue-row' ) ) {
        const itemLink = row.querySelector( '.link-gray-dark' );

        let entry = '* ';
        entry += itemLink.textContent;
        entry += '. ';

        entry += 'See ' + itemLink.href + '. ';
        entry += 'Props ' + row.querySelector( '[data-hovercard-type=user]' ).textContent + '.';
        rows.push( entry );
    }
    rows.reverse();
    return rows.join( "\n" );
})() )
```

Paste into a markdown document. For each pull request, open and determine if props should be given to anyone else.

Then mark the checkbox in the pull request list and move on to the next.

When done with the page, add the `changelogged` label to all PRs on the page, and move on to the next.
