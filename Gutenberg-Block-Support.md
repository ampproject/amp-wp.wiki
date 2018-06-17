## Core Block Support

Here are the results of running this [Bash script](https://github.com/Automattic/amp-wp/blob/ab803a1a69331e9fe5c6c441e7103c2d5291dd92/bin/create-gutenberg-test-post.sh) to test all of the blocks in the [gutenberg/core-blocks/](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks) directory.

Block | Support | Notes
--- | --- | ---
[Audio](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/audio)  | ✅|
[(Reusable) Block](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/block)  |  ✅|
[Button](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/button)  |  ✅|
[Categories](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/categories)  | ✅|
[Categories With Dropdown](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/categories)  | ❌ | Selecting an `<option>` in the dropdown doesn't redirect to the category page and this outputs an [illegal script](https://github.com/WordPress/gutenberg/blob/master/blocks/library/categories/index.php#L70) that the validator reported. See Weston's solution for the [Categories widget](https://github.com/Automattic/amp-wp/blob/develop/includes/widgets/class-amp-widget-categories.php#L70).
[Code](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/code)  |  ✅|
[Columns](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/columns)  | ✅|
[Cover Image](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/cover-image)  | ✅| 
[Cover Image](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/) With Fixed Background  | ✅| 
[Embed](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/embed)  | ✅| YouTube, Twitter, and WordPress posts display as expected. This was tested more extensively in preparing [this wiki page](https://github.com/Automattic/amp-wp/wiki/Native-WordPress-Embed-And-Shortcode-Support) (#841). Per that page, most but not all of the embeds work.
[Freeform](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/freeform)  | ✅| 
[Gallery](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/gallery)  | ✅|
[Heading](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/heading)  | ✅|
[HTML](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/html)  | ✅|
[Image](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/image)  | ✅|
[Latest Posts](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/latest-posts)  | ✅|
[List](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/list)  | ✅ | 
[More](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/more)  |  ✅
[Paragraph](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/paragraph)  | ✅ |
[Preformatted](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/preformatted)  | ✅ |
[Pullquote](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/pullquote)  | ✅
[Quote](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/quote)  | ✅ |
[Separator](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/separator)  | ✅|
[Shortcode](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/shortcode)  | ✅ | 'Gallery' and 'Caption' appear as expected. This is tested more extensively in [this wiki page](https://github.com/Automattic/amp-wp/wiki/Native-WordPress-Widget-and-Embed-Support).
[Subhead](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/subhead)  | ✅ |
[Table](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/table)  | ✅ |
[Text Columns](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/text-columns)  | ✅ |
[Verse](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/verse)  | ✅ |
[Video](https://github.com/WordPress/gutenberg/tree/ae117ef9fcecf8043e8ee459e1401c5b7bdfa1d0/core-blocks/video)  | ✅ |

**Legend**

✅ Supported 🔸 Partially supported ❌ Not supported