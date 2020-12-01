## Visit the sitemap

A sitemap is automatically generated from the page definitions in your `c3s.json` file.
Just visit **http(s)://host:port/sitemap.xml** and you'll see the XML sitemap that is compliant with all large search engines. The sitemap can also be submitted to e.g. Google Search Console.

## What's in the sitemap definition?

Keep the following remarks in mind:
 * The sitemap only lists **non-hidden** pages, except for the first defined page: it doesn't matter if that one is hidden or not.
 * All pages get a **monthly** update frequency by default.
 * All pages get a priority of **0.5** except for the homepage that gets a priority of **1.0**.