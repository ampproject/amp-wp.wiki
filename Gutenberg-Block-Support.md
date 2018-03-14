## Core Gutenberg Block Support

Here are the results of running the [Bash script](https://github.com/Automattic/amp-wp/blob/develop/bin/create-gutenberg-test-post.sh) script to test all of the `.html` blocks in [gutenberg/blocks/library/](https://github.com/WordPress/gutenberg/tree/master/blocks/library), using the Native AMP (canonical) theme [ampconf](https://github.com/xwp/ampconf/).

Block | Support | Notes
--- | --- | ---
[Audio](https://github.com/WordPress/gutenberg/tree/master/blocks/library/audio)  | ✅|
[(Reusable) Block](https://github.com/WordPress/gutenberg/tree/master/blocks/library/block)  |  ✅|
[Button](https://github.com/WordPress/gutenberg/tree/master/blocks/library/button)  |  ✅|
[Categories](https://github.com/WordPress/gutenberg/tree/master/blocks/library/categories)  | 🔸| Styling issue: the bullets are on the left, but the categories are in the center ([screenshot](https://cloudup.com/cGstQL-pPHj))
[Categories With Dropdown](https://github.com/WordPress/gutenberg/tree/master/blocks/library/categories)  | ❌ | Selecting an `<option>` in the dropdown doesn't redirect to the category page. See Weston's solution for the [Categories widget](https://github.com/Automattic/amp-wp/blob/develop/includes/widgets/class-amp-widget-categories.php#L70).
[Code](https://github.com/WordPress/gutenberg/tree/master/blocks/library/code)  |  ✅|
[Columns](https://github.com/WordPress/gutenberg/tree/master/blocks/library/columns)  | ✅|
[Cover Image](https://github.com/WordPress/gutenberg/tree/master/blocks/library/cover-image)  | ✅| 
[Cover Image](https://github.com/WordPress/gutenberg/tree/master/blocks/library/cover-image) With Fixed Background  | ✅| 
[Embed](https://github.com/WordPress/gutenberg/tree/master/blocks/library/embed)  | ✅| YouTube, Twitter, and WordPress posts display as expected. This was tested more extensively in preparing [this wiki page](https://github.com/Automattic/amp-wp/wiki/Native-WordPress-Widget-and-Embed-Support) (#841). Per that page, most but not all of the embeds work.
[Freeform](https://github.com/WordPress/gutenberg/tree/master/blocks/library/freeform)  | ✅| 
[Gallery](https://github.com/WordPress/gutenberg/tree/master/blocks/library/gallery)  | 🔸| Styling issues with 2 or 3 columns ([screenshot](https://cloudup.com/cS-_wINgLxg))
[Heading](https://github.com/WordPress/gutenberg/tree/master/blocks/library/heading)  | ✅|
[HTML](https://github.com/WordPress/gutenberg/tree/master/blocks/library/html)  | 🔸| The `<marquee>` [element is stripped](https://github.com/WordPress/gutenberg/blob/master/blocks/test/fixtures/core__html.html#L3)
[Image](https://github.com/WordPress/gutenberg/tree/master/blocks/library/image)  | 🔸| Styling issue: the caption should be centered when set to 'Align center' ([screenshot](https://cloudup.com/cudE562KX1G)) 
[Latest Posts](https://github.com/WordPress/gutenberg/tree/master/blocks/library/latest-posts)  | 🔸| Styling issue: the posts are in the center, but bullets are on the left ([screenshot](https://cloudup.com/cfEG0ETmC4N))
[List](https://github.com/WordPress/gutenberg/tree/master/blocks/library/list)  | ✅ | 
[More](https://github.com/WordPress/gutenberg/tree/master/blocks/library/more)  |  ❌| Doesn't appear
[Paragraph](https://github.com/WordPress/gutenberg/tree/master/blocks/library/paragraph)  | ✅ |
[Preformatted](https://github.com/WordPress/gutenberg/tree/master/blocks/library/preformatted)  | ✅ |
[Pullquote](https://github.com/WordPress/gutenberg/tree/master/blocks/library/pullquote)  | 🔸| Styling issue: the pullquotes aren't wide enough ([screenshot](https://cloudup.com/c88Xz-wRK_b))
[Quote](https://github.com/WordPress/gutenberg/tree/master/blocks/library/quote)  | ✅ |
[Separator](https://github.com/WordPress/gutenberg/tree/master/blocks/library/separator)  |  ❌| Doesn't appear
[Shortcode](https://github.com/WordPress/gutenberg/tree/master/blocks/library/preformatted)  | ✅ | 'Gallery' and 'Caption' appear as expected. This is tested more extensively in [this wiki page](https://github.com/Automattic/amp-wp/wiki/Native-WordPress-Widget-and-Embed-Support).
[Subhead](https://github.com/WordPress/gutenberg/tree/master/blocks/library/subhead)  | ✅ |
[Table](https://github.com/WordPress/gutenberg/tree/master/blocks/library/table)  | ✅ |
[Text Columns](https://github.com/WordPress/gutenberg/tree/master/blocks/library/text-columns)  | ✅ |
[Verse](https://github.com/WordPress/gutenberg/tree/master/blocks/library/verse)  | ✅ |
[Video](https://github.com/WordPress/gutenberg/tree/master/blocks/library/video)  | ✅ |

**Legend**

 ✅ Supported
 🔸 Partially supported
  ❌ Not supported