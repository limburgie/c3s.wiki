## Basic page setup

A website naturally consists of a set of pages. In C3S you define the different pages and their properties inside the `c3s.json` file. A minimal `c3s.json` looks like this:

```json
{
    "name": "UB33 Music",

    "pages": [
        {
            "name": "Home",
            "friendlyUrl": "home",
            "contents": "pages/home.ftl"
        },
        {
            "name": "News",
            "friendlyUrl": "latest",
            "contents": "pages/news.ftl"
        }
    ]
}
```

So first we give our website a cool name. After that, we list all pages in our site. Each page has the following base properties:

* `name`: The name of our page. We can use this name inside the page, e.g. in its HTML title or as a header in the page itself.
* `friendlyUrl`: The relative URL by which this page is accessible. So suppose our website is hosted on www.ub33-music.com, this means that www.ub33-music.com/latest will map to the News page. The slash itself should not be included in the value.
* `contents`: This references a file relative to the location of your `c3s.json` file that contains the contents of the page in question.

## Child pages

The list of pages inside `c3s.json` can be a hierarchical, multi-level list. Meaning that pages can have subpages, who in their turn can have subpages and so on. To define subpages, use the `children` property in `c3s.json`:

```json
{
    "name": "UB33 Music",

    "pages": [
        {
            "name": "Home",
            "friendlyUrl": "home",
            "contents": "pages/home.ftl"
        },
        {
            "name": "About us",
            "children": [
                {
                    "name": "History",
                    "friendlyUrl": "history",
                    "contents": "pages/history.ftl"
                },
                {
                    "name": "Group members",
                    "friendlyUrl": "members",
                    "contents": "pages/members.ftl"
                }
            ]
        }
    ]
}
```

Note that the parent page (About us) does not have to have a friendly URL if you don't want it to. Of course in that case, only the children of About us will be accessible through their respective URL.

## Hidden pages

In [page templates](Page-templating) it is common to list available pages to construct a site navigation. This can be achieved through the `${site.pages}` built-in [page variable](Page-variables). It is possible to hide pages in this navigation by specifying the `hidden` field.

E.g. suppose you have a homepage but you don't want to list it in the navigation, because your visitors can already reach the homepage by clicking the site logo in the banner. Use the `hidden` field for this purpose:

```json
{
    "friendlyUrl": "home",
    "name": "Home",
    "hidden": true,
    "contents": "pages/home.ftl"
}
```

The default value for `hidden` is `false`, so in that case you can just omit the field.

## Index page

The index page is the page your site visitor is redirected to if no relative URL is used. By default, the index page is the first page inside the list of pages. So in the above example, www.ub33-music.com will redirect to the Home page.

You can however change this behaviour by specifying an `indexPage`. Its value should always point to a `friendlyUrl` specified in the list of pages. For example:

```json
{
    "name": "UB33 Music",

    "indexPage": "latest",

    "pages": [
        {
            "name": "Home",
            "friendlyUrl": "home",
            "contents": "pages/home.ftl"
        },
        {
            "name": "News",
            "friendlyUrl": "latest",
            "contents": "pages/news.ftl"
        }
    ]
}
```

The configuration above makes News the index page. So, www.ub33-music.com will redirect to the News page instead of the Home page.