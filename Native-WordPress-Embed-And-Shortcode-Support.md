Embed/Shortcode | Support | Note
--- | --- | ---
[Caption](https://codex.wordpress.org/Caption_Shortcode) Shortcode | ✅
[Gallery](https://codex.wordpress.org/Gallery_Shortcode) Shortcode | ✅ 
Media Image | ✅
Media Video Playlist | ✅
Media Audio Playlist | ✅
[Media Video](https://codex.wordpress.org/Video_Shortcode) Shortcode | ✅
[Media Audio](https://codex.wordpress.org/Audio_Shortcode) Shortcode | ✅
Post Embed | ✅
[Amazon](http://amazon.com) Embed | ✅
[Animoto](http://animoto.com) Video Embed | ✅
[Cloudup](http://cloudup.com) Image Embed |✅
[Cloudup](http://cloudup.com) Video Embed |  ✅
[CollegeHumor](http://collegehumor.com) Video Embed | ❌| Due to an issue with CollegeHumor. "The embed attempts to load http content through an https amp-iframe src (amp-iframe requires https)." See [#841 (comment)](https://github.com/Automattic/amp-wp/issues/841#issuecomment-368612165).
[DailyMotion](http://dailymotion.com) Video Embed | ✅
[Facebook](http://facebook.com) Post Embed | ✅
[Facebook](http://facebook.com) Video Embed | ✅
[Flickr](http://flickr.com) Image Embed | ✅
[Flickr](http://flickr.com) Video Embed | 🔸 | Thumbnail appears, but there's no video player. It outputs a `<script>` that's disallowed by AMP. Ryan sent a support email to Flickr, but hasn't heard back. See [#841 (comment)](https://github.com/Automattic/amp-wp/issues/841#issuecomment-377036632).
[Funny Or Die](https://www.funnyordie.com) Video Embed | ✅
[Hulu](https://hulu.com) Embed | N/A | Only shows a black box on non-AMP and AMP. See [#1218 (comment)](https://github.com/Automattic/amp-wp/pull/1218#issuecomment-399341678)
[Imgur](https://imgur.com) Embed | ✅ | Supported, see [#1218](https://github.com/Automattic/amp-wp/pull/1218)
[Instagram](http://instagram.com) Embed | ✅
[Issuu](http://isuu.com) Embed |  ✅
[Kickstarter](http://kickstarter.com) Embed | N/A | Doesn't display on non-AMP or AMP, using either the "Project short link" or `iframe` URL from this [example project](https://www.kickstarter.com/projects/1848290061/spirits-the-soul-collector-part-1/widget).
[MeetUp](http://meetup.com) Embed | ✅
[Mixcloud](http://mixcloud.com) Embed | ✅
[Polldaddy](http://polldaddy.com) Embed | ✅
[Photobucket](http://photobucket.com) Embed | N/A | [Not supported](https://github.com/Automattic/amp-wp/issues/841#issuecomment-377036632) on non-AMP or AMP
[Reddit](http://reddit.com) Embed | 🔸| There's still a styling issue, probably related to [amphtml#11869](https://github.com/ampproject/amphtml/issues/11869)
[ReverbNation](http://reverbnation.com) Embed | ✅
[Screencast](http://screencast.com) Embed | N/A | Doesn't display on non-AMP or AMP URLs, due to use of `.swfs` file. See [#841 (comment)](https://github.com/Automattic/amp-wp/issues/841#issuecomment-368612165).
[Scribd](http://scribd.com) Embed | ✅
[SlideShare](http://slideshare.net) Embed | ✅
[SmugMug](http://www.smugmug.com) Embed | ✅
[Someecards](https://www.someecards.com) Embed | ✅
[SoundCloud](http://soundcloud.com) Embed | ✅
[Speaker Deck](http://speakerdeck.com) Embed | ✅
[Spotify](http://spotify.com) Embed | ✅
[Ted](http://ted.com) Embed | ✅
[Tumblr](http://tumblr.com) Embed  | ✅
[Twitter](http://twitter.com) Embed | ✅
[VideoPress](http://videopress.com) Embed | ✅
[Vimeo](http://vimeo.com) Embed | ✅
[Vine](https://vine.co) | N/A | Vine has been retired, and is "in an archived state"
[WordPress Plugin Directory](http://wordpress.org/plugins) Embed | ✅
[WordPress.tv](http://wordpress.tv) Embed |  ✅
[YouTube](http://youtube.com) Embed | ✅

**Legend**

* ✅   Supported
* 🔸   Partially supported
*  ❌   Not supported
* N/A Not supported in non-AMP or AMP