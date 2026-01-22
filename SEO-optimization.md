- We have a structure such that when search bots come, we give them a cached version of the page.
Cached pages are stored in MongoDB.
https://developers.google.com/search/docs/crawling-indexing/overview-google-crawlers#user_agent_version
- We created separate branch where it is easy to see page that we give and possible to debug. [#6133](https://github.com/Waiviogit/waivio/issues/6133)
- Change page caching for SEO (using CDN) [#6285](https://github.com/Waiviogit/waivio/issues/6285)
- [SEO / shop] The text version does not contain descriptions of links; it is also useful to have pictures with alt texts in the full version [#6005](https://github.com/Waiviogit/waivio/issues/6005)
- [SEO / shop] Cont: 3277 (6036) - 1. link text "name - title"; 2. title; 3. title (from base object); 4. general menu [#6152](https://github.com/Waiviogit/waivio/issues/6152)
- [seo / title] Add an updated title to the object page name within the tab title (title tag) on social sites to provide more information to SEO bots. [#6589](https://github.com/Waiviogit/waivio/issues/6589)
- [SEO / post] there are no menus, comments, links to hashtags, objects and users are also important (top 30 likes, all re-blogs) [#6006](https://github.com/Waiviogit/waivio/issues/6006)
- [SEO / newsfeed] the cached version of text has no links, no content, no menus. Source is a little better, but without links. [#6003](https://github.com/Waiviogit/waivio/issues/6003)
- Fix sitemap, replace checklist word to object for lists and pages. [#6896](https://github.com/Waiviogit/waivio/issues/6896)
- [system / user] Move page generation from front-server to client browser (for users) [#6748](https://github.com/Waiviogit/waivio/issues/6748)
- SEO fixes [#7217](https://github.com/Waiviogit/waivio/issues/7217)
- Change redirect from 302 to 301 for search bots [#7256](https://github.com/Waiviogit/waivio/issues/7256)
- [social.gifts / indexing] perhaps you need to add all search pages with brands, departments, tags, etc. to sitemap.xml (so that there are no redirects) and do not make canonical on them (so that this page is indexed in Google Search). [#7216](https://github.com/Waiviogit/waivio/issues/7216) [#7214](https://github.com/Waiviogit/waivio/issues/7214)
- [social.gifts / SEO] on product pages, Google Search recognizes the product, but complains that we provide the “priceValidUntil” field. You need to add a field and give it the value one month ahead from the current date. [#6876](https://github.com/Waiviogit/waivio/issues/6876)
- [SEO / products] Google Search Console reports that the products are missing the "priceValidUntil" parameters (in "offers"); "review"; "aggregateRating" [#6259](https://github.com/Waiviogit/waivio/issues/6259)
- [sites / bots] The same rules should apply to social sites as on Waivio regarding bot access and request limitations. [#8147](https://github.com/Waiviogit/waivio/issues/8147)


"Not-seo" bots blocked:
- Add mechanism that will block bots [#6339](https://github.com/Waiviogit/waivio/issues/6339)
- Redirect by sitemap for seo bots [#6458](https://github.com/Waiviogit/waivio/issues/6458)
- Fix Bot limits for non-seo bots (Do it for all social sites) [#6395](https://github.com/Waiviogit/waivio/issues/6395)

Currently, we are blocking non-SEO bots if they access our sites more than 2500 times in total, or 500 times on a single site. SEO bots are not subject to blocking. Additionally, we implement a 302 redirect to Waivio for all bots if the page they intend to visit is not listed in the site's sitemap.



