=== Kreativ Smart Related Posts ===
Contributors: anolaru
Tags: related posts, internal links, ai, seo
Requires at least: 5.8
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.3.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Show related posts automatically and help readers discover more of your content.

== Description ==

Help readers find their next article with related content shown below your posts. Kreativ Smart Related Posts matches published content using shared categories, tags, or other public taxonomies. Choose how recommendations look and fine-tune what appears.

Recommendations can appear automatically on posts, or you can place them with a block or shortcode. AI is optional: matching works without an AI provider or API key. For additional semantic re-ranking, you can configure the WordPress AI Client.

For automatic matches, publish at least two posts with a shared category or tag. If there are no matches, you can choose to show recent posts or posts by the same author instead.

= Make recommendations your own =

* Display recommendations automatically after selected content types, or place them with a block or shortcode.
* Choose a grid, list, or minimal layout and customize thumbnails, accent color, columns, and card radius.
* Pin or exclude specific content using the editor's manual controls.
* Choose whether to show excerpts, dates, categories, or fallback posts.
* Cache results and optionally enable background AI re-ranking through the WordPress AI Client.
* Preview recommendations for published content and get help when no matches are found.
* Opt in to displaying and recommending pages and public custom post types, including matches through shared public taxonomies.

AI is optional and disabled by default. Taxonomy matching works without an AI provider or API key.

Backwards compatibility:
- Existing installations retain the legacy shortcodes `[smart_related_posts]` and `[kreativ_related_articles]` when those names are not already registered by another plugin.
- Sites previously using direct OpenAI must configure a WordPress AI provider and explicitly re-enable AI re-ranking. Older WordPress versions continue to display taxonomy-based recommendations.

== Source Code ==

All plugin source files, including the block editor JavaScript and CSS, are included in the plugin. No build step is required. The maintained source is available at https://github.com/aolaru/kreativ-smart-related-posts.

== Installation ==

1. In your WordPress dashboard, go to **Plugins > Add New Plugin** and search for **Kreativ Smart Related Posts**.
2. Install and activate the plugin. Alternatively, upload its ZIP through **Plugins > Add New Plugin > Upload Plugin**.
3. Open **Smart Related Posts** in the dashboard sidebar to choose a layout, number of posts, and display options.
4. Automatic insertion is enabled by default for single posts. To place recommendations manually instead, turn it off in the settings and add the **Kreativ Smart Related Posts** block or `[kreasmre_related_posts]` shortcode to a post.
5. To customize recommendations for an individual post, use its manual include and exclude controls in the post editor.
6. Use **Preview related posts** on the settings page to check saved settings against a published post. The preview does not run AI or show cached AI rankings.
7. To include pages or custom post types, select them separately under **Display on content types** and **Recommend content types**. Existing sites remain post-only by default.

Pages have no categories or tags by default. For automatic matches, register a shared public taxonomy for both source and recommended types. Alternatively, pin items manually or select a fallback mode.

Optional AI re-ranking requires WordPress 7.0 or later, a configured WordPress AI Client text-generation provider, and caching. Review your provider's privacy policy before enabling it.

== Screenshots ==

1. Related posts displayed on a live Kreativ Font article using the grid layout.
2. Pin or exclude related posts with the editor's per-post controls.
3. Preview the related-posts block and customize its layout in the block editor. The preview uses example titles.

== Frequently Asked Questions ==

= Does this plugin require AI? =
No. Core related-post matching works without AI. Optional AI re-ranking requires WordPress 7.0 or later and a configured text-generation provider for the WordPress AI Client.

= What data is sent to the configured AI provider? =
Only when AI re-ranking is enabled and a provider is configured, the plugin sends:
- Source post title and excerpt
- Candidate post IDs, titles, and excerpts

= Does the plugin cache results? =
Yes. Related results are cached with WordPress transients to reduce repeated database lookups and API calls. Cache duration is configurable, and caches are cleared when relevant content or taxonomy assignments change.

= Does AI ranking slow down page loads? =
Visitors receive taxonomy-based recommendations immediately. When enabled, AI ranking refreshes in the background through WP-Cron, and later visits use the cached AI results. Caching must be enabled for background AI ranking; with caching disabled, only taxonomy-based results are used. Sites with WP-Cron disabled need a server cron job to process scheduled WordPress events.

= What happens when content has no shared taxonomy matches? =
By default, no recommendations are displayed. In the plugin settings, you can choose to show latest posts or posts from the same author instead. You can also pin recommendations manually.

= Does the plugin create custom database tables? =
No.

== External Services ==

When you enable AI re-ranking, source post titles and excerpts and candidate IDs, titles and excerpts are sent through the WordPress AI Client to the provider configured for your site. Consult that provider's privacy policy and terms before enabling it. This requires WordPress 7.0 or later, a configured text-generation provider, and caching. Requests run in a scheduled background task for published posts. No external AI request is made by default.

== Changelog ==

= 1.3.0 =
* Added opt-in support for pages and public custom post types, with separate display and recommendation settings.
* Extended matching to shared public taxonomies and updated the preview, editorial overrides, cache invalidation, and optional AI ranking.
* Added getting-started guidance, a published-post preview, and troubleshooting for empty recommendations.
* Added a direct link to support and feedback.

= 1.2.3 =
* Removed the direct OpenAI integration. AI re-ranking now uses the WordPress AI Client only.
* Existing direct OpenAI users must configure a WordPress AI provider and explicitly re-enable AI re-ranking.

= 1.2.2 =
* Added distinctive prefixes and backwards-compatible migration of existing settings and overrides.
* Added optional WordPress AI Client integration on WordPress 7.0 and later.
* Provided readable block editor CSS and documented the public source repository.
* Corrected the WordPress.org contributor username.

= 1.2.1 =
* Restricted post search to published posts and protected saved unpublished selections with per-post permission checks.
* Fixed cache invalidation for persistent object caches and rechecked publication status on cache hits.
* Shared block attribute defaults between PHP and JavaScript using block.json.
* Added block API v3 support for current editors, with v2 compatibility for older WordPress versions.
* Moved AI ranking to WP-Cron with a worker lock, retry cooldown, and stale-job protection.
* Prevented duplicate auto-insertion alongside a shortcode or block and excluded secondary content loops.
* Ranked all taxonomy matches by relevance before applying the candidate limit.
* Limited block and shortcode output to 12 posts and cleaned up background tasks on deactivation.
* Improved output escaping and translator guidance for submission checks.

= 1.2.0 =
* Added searchable manual include/exclude post picker in the post editor.
* Added display controls for accent color, thumbnails, image ratio, grid columns, and card border radius.
* Added fallback modes for posts with no category/tag matches.
* Added display options for link target, date, category, and heading tag.
* Improved block editor preview to show styled grid/list/minimal previews.
* Extended shortcode and block attributes for the new display options.

= 1.1.0 =
* Rebranded to Kreativ Smart Related Posts for broad public use.
* Added strict option sanitization.
* Added external services disclosure in settings/readme.
* Added dynamic block namespace update.
* Added uninstall cleanup for options and transients.
* Added readable block editor script file instead of inline compressed block code.
* Added cache invalidation when posts or terms change.
* Improved AI re-ranking fallback to preserve the requested number of posts.
* Added translation bootstrap for PHP and block editor strings.
* Added backward-compatible shortcode alias.

= 1.0.0 =
* Initial release.
