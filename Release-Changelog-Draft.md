# 2.1

Some key features in this release include:

* **Customizable Paired URL Structures**: For paired AMP sites (using Reader or Transitional template modes) you can finally customize the paired AMP URLs, including using `/amp/`, `?amp=1`, `?amp`, or even a completely custom URL scheme.   
* **Redesigned AMP Validation in Block Editor:** Validation errors in the block editor are now much less obtrusive as they now appear in a sidebar in the block editor. Additionally, validation now happens asynchronously which greatly speeds up saving when DevTools is enabled.
* **Visual refresh of validation screens:**
* **Hero Image Prerendering:** Hero images (like custom logo, header image, and featured image) are identified on the page and they will now get prerendered (skipping lazy-loading) to ensure they do not negatively impact the Largest Contentful Paint (LCP) metric in Core Web Vitals (CWV).
* **Serving AMP scripts as ES modules to modern browsers:** To reduce the amount of JavaScript that is served to visitors, modern browsers will now be served `module` scripts.

For the full list of changes in this release, please see the [2.1 milestone](https://github.com/ampproject/amp-wp/milestone/28?closed=1), with [55 closed issues](https://github.com/ampproject/amp-wp/issues?q=is%3Aissue+milestone%3Av2.1) and [98 merged pull requests](https://github.com/ampproject/amp-wp/pulls?q=milestone%3Av2.1+is%3Amerged+-label%3Adependencies) (minus dependency updates).

Read on for the full details.

## Changelog

### Routing

* **Customizable Paired URL Structures**: One of the most frequent requests we've received over the years is to have more control over the structure of paired AMP URLs. (Remember that paired URLs only apply to Transitional/Reader template modes since Standard template mode is AMP-first in that the canonical URLs themselves are AMP.) Historically, the `/amp/` URL endpoint was limited to single post URLs in Reader mode for the legacy post templates, whereas the `?amp` query param was used for pages and all URLs in Transitional mode and any AMP page using a Reader theme. These restrictions have been lifted, so now you can use any paired URL structure you like regardless of whether you're in Transitional or Reader mode and irrespective of the template being viewed. By default the `?amp=1` query param is used as the paired URL structure for new installs, but you can also use the `/amp/` endpoint suffix for all paired URLs. You can even implement a totally custom structure, such as a subdomain or using a path prefix. https://github.com/ampproject/amp-wp/issues/2204, https://github.com/ampproject/amp-wp/pull/5558, https://github.com/ampproject/amp-wp/pull/4312, https://github.com/ampproject/amp-wp/issues/5861, https://github.com/ampproject/amp-wp/pull/5862, https://github.com/ampproject/amp-wp/issues/2062, https://github.com/ampproject/amp-wp/issues/3357

![image](https://user-images.githubusercontent.com/134745/100795935-b6ecfd00-33d4-11eb-9876-f49ef7bab045.png)

* **Improved support for late-defined AMP slugs.** If you happen to change the AMP slug (query var) from the default `amp` to something else like `lite`, you can do so either via the `amp_query_var` filter or via the (deprecated) `AMP_QUERY_VAR` constant. In early versions of the AMP plugin, this customization was commonly done in the theme. However, this happens much too late for the AMP plugin to be able to switch to a Reader theme or now to properly route paired AMP requests. Instead of limiting the user to the AMP Legacy theme and the `?amp=1` paired URL structure, when the query var is defined late it is now cached in an option so that it can be made available early in WordPress's execution (at `plugins_loaded`). Since such late-defined slugs are still not ideal, a new Site Health check will recommend that you move it from the theme to a plugin. https://github.com/ampproject/amp-wp/pull/6125

### Validation

* **Visual refresh of validation screens.** The way to represent “unreviewed” validation errors has changed. Instead of being styled like unmoderated comments with an orange background, they now appear with bolded text and a white background. In contrast, reviewed errors get a gray background and unbolded text. In this way, they are styled similarly to unread/read messages in an email client. When the invalid markup causing a validation error is kept, then the error gets a red left border. This new design language is carried throughout all the validation screens as well as the new AMP Validation sidebar in the block editor. https://github.com/ampproject/amp-wp/issues/5995, https://github.com/ampproject/amp-wp/pull/6067

![Updated design for validation errors on validated URL screen](https://user-images.githubusercontent.com/3411173/116415934-bd9a6780-a7ee-11eb-9b59-5bede410dead.png)

* **Copying Validation Errors to Clipboard:** When on the Validated URL screen, you can now copy to the clipboard the full JSON data for a validation error or all validation errors for a URL. This should greatly facilitate getting support. https://github.com/ampproject/amp-wp/issues/5209, https://github.com/ampproject/amp-wp/pull/5500, https://github.com/ampproject/amp-wp/issues/5825, https://github.com/ampproject/amp-wp/pull/5835

### Editor

* **Redesigned AMP Validation in Block Editor:** Checking for validation issues is no longer performed synchronously during post updates, greatly speeding up the save process. When AMP validation errors are reported in the editor, previously they were displayed as inline warning notices with each block which had an AMP validation error. This was obtrusive and it could break the layout of nested blocks. These inline warnings have been eliminated in favor of showing all the validation information in an AMP Validation sidebar in the editor. A block toolbar button indicates when there is an error and provides a shortcut to open the sidebar. The validation errors in the sidebar provide much more information than the inline notices previously did, including the theme/plugin responsible for the error. AMP validation has also been removed from the Classic Editor. https://github.com/ampproject/amp-wp/issues/3821, https://github.com/ampproject/amp-wp/pull/5589, https://github.com/ampproject/amp-wp/pull/5929, https://github.com/ampproject/amp-wp/issues/2069, https://github.com/ampproject/amp-wp/pull/5741, https://github.com/ampproject/amp-wp/pull/5996

Before | After
-------|------
![Validation errors in block editor before](https://user-images.githubusercontent.com/134745/117373753-ba534b80-ae80-11eb-833a-4dc22a85ac7b.png) | ![Validation errors in block editor after](https://user-images.githubusercontent.com/134745/117373756-bb847880-ae80-11eb-8a6f-d952bc71d2bc.png)

* **Introduce AMP status panel to document sidebar and pre-publish checks.**  To improve visibility of AMP validation issues in the block editor when developer tools are enabled, the “Enable AMP” toggle has been moved to a new AMP panel in the document sidebar. This panel now includes the validation status message and a button to take you to the AMP Validation sidebar. This same panel is also now presented in the pre-publish checks. (https://github.com/ampproject/amp-wp/issues/5997, https://github.com/ampproject/amp-wp/pull/6027, https://github.com/ampproject/amp-wp/pull/6022)

Before | After
-------|-----
![post-sidebar-before](https://user-images.githubusercontent.com/134745/117375582-23888e00-ae84-11eb-80b6-077def63cc82.png) | ![post-sidebar-after](https://user-images.githubusercontent.com/134745/117375584-24b9bb00-ae84-11eb-8707-be994838fd7b.png)

### Optimizer

* **Hero Image Prerendering**: To reduce the Largest Contentful Paint ([LCP](https://web.dev/lcp/)) metric, the AMP Optimizer now prerenders hero image(s). It will automatically detect the first image in the page to prerender, but you can manually designate which images should be prerendered by adding the `data-hero` attribute. For core themes there is a transformer which is tuned to automatically identify hero candidates among the header image, custom logo, featured image, initial cover block, and initial image block. This transformer will likely be enabled by default in the future once we've tested with more themes. https://github.com/ampproject/amp-wp/issues/5055, https://github.com/ampproject/amp-wp/pull/5350, https://github.com/ampproject/amp-wp/issues/5824, https://github.com/ampproject/amp-wp/issues/5923, https://github.com/ampproject/amp-wp/pull/5934, https://github.com/ampproject/amp-wp/pull/6168
* **Improve hero image determination.** The first beta included a `DetermineHeroImages` transformer which automatically identified the custom logo, header image, featured image, and content-initial cover/image blocks. However, it was only enabled by default for core themes since there were known cases where it failed to properly identify hero images, erroneously causing some images outside of the initial viewport to be prerendered. These issues have been fixed and the transformer is now enabled by default. A new `HeroCandidateFiltering` service uses filters to inject the `data-hero-candidate` attribute into the custom logo and custom header images as well as in the attachment image which is the featured image for the first post in the main query. If these filters missed identifying a hero image candidate, then the `DetermineHeroImages` transformer will mark all non-lazy loaded images which occur before the `main` element (or the first `.entry-content`) as hero image candidates. Additionally, when the original `img` had `loading=lazy` this is now preserved on the prerendered image which mitigates the risk of accidentally marking an image out of the first viewport as a hero image. Lastly, beyond just considering the content-initial Cover block and Image block, now any image appearing as a descendant of the first content element will be considered as a hero. Note that currently only two images get identified as heroes for prerendering (but see https://github.com/ampproject/amp-toolbox-php/issues/55#issuecomment-818090508). If you want to have total control over which images are designated as heroes, you can add the `data-hero` attribute yourself. (https://github.com/ampproject/amp-wp/pull/6062, https://github.com/ampproject/amp-wp/issues/6061, https://github.com/ampproject/amp-toolbox-php/pull/141, https://github.com/ampproject/amp-toolbox-php/pull/149, https://github.com/ampproject/amp-toolbox-php/pull/144, https://github.com/ampproject/amp-toolbox-php/pull/141, https://github.com/ampproject/amp-toolbox-php/pull/136, https://github.com/ampproject/amp-toolbox-php/pull/135, https://github.com/ampproject/amp-toolbox-php/pull/115)
* **Serve AMP scripts as ES modules to modern browsers.** The `RewriteAmpUrls` optimizer transformer was [ported](https://github.com/ampproject/amp-toolbox-php/pull/119) to [amp-toolbox-php](https://github.com/ampproject/amp-toolbox-php/). This transformer rewrites AMP `script` tags to use `type=module` for supporting browsers. These scripts are comprised of ES modules which reduce the overall amount of code since polyfills for older browsers are omitted. Support for older browsers remains by serving the original AMP scripts with `nomodule`. This transformer also allows opting-in to the LTS versions of AMP scripts (cf. https://github.com/ampproject/amp-wp/issues/4600). Additional changes will facilitate script [self-hosting](https://github.com/ampproject/amp-wp/issues/5581) in a future release. (https://github.com/ampproject/amp-wp/pull/6037, https://github.com/ampproject/amp-toolbox-php/pull/140, https://github.com/ampproject/amp-toolbox-php/pull/130, https://github.com/ampproject/amp-toolbox-php/pull/122)
* **Optimization of `amp-bind`.** A new transformer has been added to the Optimizer which improves performance of `amp-bind` by making it faster to locate the elements that have bound attributes when server-side rendering is enabled (as it is by default). https://github.com/ampproject/amp-wp/pull/6117, https://github.com/ampproject/amp-toolbox-php/issues/84, https://github.com/ampproject/amp-toolbox-php/pull/162

The [amp-toolbox-php](https://github.com/ampproject/amp-toolbox-php/) package was updated to include changes from the [0.5.0](https://github.com/ampproject/amp-toolbox-php/milestone/7?closed=1) milestone.

The [amp-toolbox-php](https://github.com/ampproject/amp-toolbox-php/) package was updated to include changes from the [0.3.0](https://github.com/ampproject/amp-toolbox-php/releases/tag/0.3.0) and [0.4.0](https://github.com/ampproject/amp-toolbox-php/releases/tag/0.4.0) releases. Again, for all changes see [issues and PRs](https://github.com/ampproject/amp-wp/issues?q=milestone%3Av2.1+closed%3A2021-03-20T03%3A07%3A11Z..2021-04-15T05%3A00%3A00+-author%3Aapp%2Fdependabot-preview) closed since [2.1-beta1](https://github.com/ampproject/amp-wp/releases/tag/2.1.0-beta1).

### Reader Mode

* **Editor theme support styling from primary theme now applies to Reader templates.** If you added blocks that used any colors from the primary theme's palette (defined in the `editor-color-palette` theme support), these predefined colors would be entirely absent when you viewed an AMP page in Reader mode—both for AMP Legacy templates and Reader themes. Styles were likewise missing for gradient presets (`editor-gradient-presets`) and font sizes (`editor-font-sizes`). This has now been fixed. All styles for these theme support features are now dynamically generated in PHP for inclusion on AMP pages. On the AMP Legacy templates, where the primary theme context is present, the theme support features are pulled straight from `get_theme_support()`. When a Reader theme is active, however, the primary active theme's support features are not registered in memory; in this case, the active theme's support features are stored in an option so that they can then be available when the plugin switches to another theme for serving AMP pages in Reader mode. https://github.com/ampproject/amp-wp/issues/5229, https://github.com/ampproject/amp-wp/pull/6042

### Embeds

* **Support for PDF embeds in File block.** In Gutenberg 10.5, the File block now supports embedding PDFs (see https://github.com/WordPress/gutenberg/pull/30857). When such a File block appears on an AMP page, its `object[type=application/pdf]` element will be automatically converted into an [`amp-google-document-embed`](https://amp.dev/documentation/components/amp-google-document-embed/?format=websites) element. https://github.com/ampproject/amp-wp/issues/6083, https://github.com/ampproject/amp-wp/pull/6112
* Fix support for Instagram Reel permalinks. https://github.com/ampproject/amp-wp/issues/6169, https://github.com/ampproject/amp-wp/pull/6170

### CSS

* **Inherit `object-fit` and `object-position` styles.** In the past when your theme used `object-fit`/`object-position` style properties on images and videos they would not show up on AMP pages when the `img` and `video` elements were converted into `amp-img` and `amp-video` respectively. This required having to add additional AMP-specific styling. This is no longer the case as the `img` and `video` elements that AMP creates inside of `amp-img` and `amp-video` now have default styling to `inherit` these style properties. This also applies to the `noscript` fallback images/videos. Special support for core themes and the Cover block were able to be removed, and cases in other themes/plugins should now more often work out of the box. The overall CSS is also reduced. (https://github.com/ampproject/amp-wp/pull/5955, https://github.com/ampproject/amp-wp/issues/6028)

### CLI

* **Add `wp amp optimizer` WP-CLI command.** _(Experimental)_ The AMP Optimizer from [amp-toolbox-php](https://github.com/ampproject/amp-toolbox-php/) is bundled with the AMP plugin and its CLI interface is now accessible via WP-CLI. New commands include `wp amp optimizer optimize`, `wp amp optimizer transformer list`, and `wp amp optimizer transformer config`. See [pull request](https://github.com/ampproject/amp-wp/pull/6063) for details. (https://github.com/ampproject/amp-wp/issues/6053, https://github.com/ampproject/amp-wp/pull/6063, https://github.com/ampproject/amp-wp/issues/6064, https://github.com/ampproject/amp-wp/pull/6065, https://github.com/ampproject/amp-toolbox-php/pull/150, https://github.com/ampproject/amp-toolbox-php/pull/92, https://github.com/ampproject/amp-toolbox-php/pull/139)

### QA Tester

Also [merged](https://github.com/ampproject/amp-wp/pull/4770) since the second beta is the a new [QA Tester Plugin](https://github.com/ampproject/amp-wp/wiki/Development-Builds#-qa-tester) which can be installed to greatly facilitate switching between prereleases and builds for unmerged pull requests.



### Onboarding Wizard

...

### Settings Screen

...

### Mobile Redirection

...

#### Client-side vs Server-side Redirection

...

### Developer Tools

...

#### Toggling Developer Tools

...

#### Developer Tools Validation Screens

...


### Template Mode Selection and Template Availability

* ...



### Initialization

* ...


### Sanitization and Conversion

* ...



### Parsing

* ...

### Schema.org Metadata

* ...

### Site Health

* ...

### AMP Spec

* ...

### Misc Bugfixes

* ...

### Infrastructure and Testing

* ...

### Dependencies

* ...

### Architecture

* ...

### Performance

* ...

### Documentation

* ...

### Removed

* **Deprecated/removed rarely-used AMP-specific settings:** The block editor included various settings that controlled some low-level details of AMP, including whether an image got the `noloading` attribute or what AMP `layout` should be applied for a given block. These were just confusing for users and were not helpful, especially since they didn't apply to the non-AMP version of the page (which will no longer necessarily be the case with [Bento AMP](https://blog.amp.dev/2021/01/28/bento/)). For this reason, those settings as well as fit-text and AMP-specific blocks have been deprecated or removed. These features make more sense in ecosystem plugins; for example instead of an `amp-mathml` block, users should rather use the AMP-compatible [MathML Block](https://wordpress.org/plugins/mathml-block/) plugin. Not all AMP-specific settings have been removed, for example the carousels or lightboxes on galleries, but they'll be revisited at a later date. Users of the editor should not need to know anything about AMP and they needn't see "AMP" mentioned anywhere unless they want those technical details. https://github.com/ampproject/amp-wp/issues/4554, https://github.com/ampproject/amp-wp/issues/4555, https://github.com/ampproject/amp-wp/issues/4556, https://github.com/ampproject/amp-wp/pull/5575, https://github.com/ampproject/amp-wp/pull/5573, https://github.com/ampproject/amp-wp/pull/5574

* ...

## Props

Thanks to the many contributors who made this release possible through work on development, design, testing, project management, and more:

...

## Installation

Now available to [install via WordPress.org](https://wordpress.org/plugins/amp/).

You can also install the `amp.zip` build linked below by [uploading it in the WordPress admin](https://wordpress.org/support/article/plugins-add-new-screen/#upload-plugins).

<!--To install as a Git submodule, consider [2.1.0-built](https://github.com/ampproject/amp-wp/releases/tag/2.1.0-built).-->
