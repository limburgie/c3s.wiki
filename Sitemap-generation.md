## Visit the sitemap

A sitemap is automatically generated from the page definitions in your `c3s.json` file.
Just visit **http(s)://host:port/sitemap.xml** and you'll see the XML sitemap that is compliant with all large search engines. The sitemap can also be submitted to e.g. Google Search Console.

## What's in the sitemap definition?

Keep the following remarks in mind:
 * The sitemap only lists **non-hidden** pages, except for the first defined page: it doesn't matter if that one is hidden or not.
 * The index page gets a priority of `1.0`. All other pages get no priority.
 * Multilingual sites will show alternate links for all translations.

Example for a multilingual site:

```xml
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">
   <url>
      <loc>http://www.ub33.com</loc>
      <priority>1.0</priority>
   </url>
   <url>
      <loc>http://www.ub33.com/home</loc>
      <xhtml:link rel="alternate" hreflang="en" href="http://www.ub33.com/en/home"/>
      <xhtml:link rel="alternate" hreflang="nl" href="http://www.ub33.com/nl/home"/>
   </url>
   <url>
      <loc>http://www.ub33.com/news</loc>
      <xhtml:link rel="alternate" hreflang="en" href="http://www.ub33.com/en/news"/>
      <xhtml:link rel="alternate" hreflang="nl" href="http://www.ub33.com/nl/news"/>
   </url>
   <url>
      <loc>http://www.ub33.com/contact</loc>
      <xhtml:link rel="alternate" hreflang="en" href="http://www.ub33.com/en/contact"/>
      <xhtml:link rel="alternate" hreflang="nl" href="http://www.ub33.com/nl/contact"/>
   </url>
</urlset>
```