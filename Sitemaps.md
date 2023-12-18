
https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap
https://www.sitemaps.org/protocol.html

## Sitemap for waivio
Waivio sitemap includes:
- all objects
- users
- posts

Url /sitemap.xml

Example, if the number of urls is up to 50000
```
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
   <url>
      <loc>http://example.com/page1.html</loc>
   </url>
   <!-- additional URL entries go here -->
</urlset>

```
Example, if there are more than 50,000 urls, then there will be a common sitemap with links to each sitemap (where are these 50,000 urls) 
```
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
   <sitemap>
      <loc>http://example.com/sitemap1.xml</loc>
   </sitemap>
   <sitemap>
      <loc>http://example.com/sitemap2.xml</loc>
   </sitemap>
   <!-- additional Sitemap entries go here -->
</sitemapindex>
```


## Sitemap for social sites 
Sitemap for social site should include all objects that related to site (have authority).
Main utl will be: https://{site}/sitemap.xml
Sitemap with max 50000 urls should be enough.

```
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
   <url>
      <loc>http://example.com/page1.html</loc>
   </url>
   <!-- additional URL entries go here -->
</urlset>

```


### Additional information
- [social sites / sitemap] Add sitemap for social site [#5993](https://github.com/Waiviogit/waivio/issues/5993)
- [waivio / sitemap] Add sitemap for waivio [#5995](https://github.com/Waiviogit/waivio/issues/5995)
