C3S has a straightforward and SEO friendly way of handling request parameters. This page explains the underlying mechanism and shows you how to retrieve request parameter values inside your pages and templates.

## URI format

Whenever a request arrives at C3S, the request URI is split into different parts using `/` as a delimiter. The first part is always the friendly URL of the page. The other parts are considered as an ordered list of request parameter values.

Consider e.g. the following URL:

```
http://www.c3s-quickstart.com/players/andy-gray/results/2
```

In this example, `players` is the friendly URL of the page, while `andy-gray`, `results` and `2` are considered request parameters for this page.

## Reading request parameters

In page or template contents, request parameters can be retrieved using the built-in `request.params` [page variable](Page-variables). This results in an array of strings. In the above example, this array would have 3 values. So in the page contents representing the `players` friendly URL, you could do something like this:

```ftl
<#assign player = request.params[0]>
<#assign detail = request.params[1]>
<#assign page = request.params[2]>

Showing page ${page} of the ${detail} for ${player}.
```

Notice how request parameters in C3S don't have a name, only a value. So their position in the URI decides how they should be interpreted.

## Usage in context of content repositories

In C3S' supported [content repositories](Content-repositories), each content item can be identified by a so-called **slug**, a URL-friendly ID. E.g. if you have a content item representing a news item and the title of the news is "Apple sold more iPads than iPhones in 2018", the slug would be `apple-sold-more-ipads-than-iphones-in-2018`.

Typically you want to use these kinds of slugs in your URLs:

```
http://www.iphonetopia.com/news/apple-sold-more-ipads-than-iphones-in-2018
```

In the contents of the news page, you can then retrieve the full content item by its slug:

```ftl
<#assign item = api.query("news").with("uid", request.params[0]).findFirst()>
<h1>${item.getText("title")</h1>
...
```