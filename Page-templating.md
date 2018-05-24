## Use case for templating

In [Define pages](Define%20pages) we explained how to create a basic page structure. In this base example, each page references its own content file inside `c3s.json` via the `contents` field.

```json
{
    "friendlyUrl": "home",
    "name": "Home",
    "contents": "pages/home.ftl"
}
```

In real-live websites however, pages usually inherit their structure from a shared **template**, which contains some static components such as header, navigation, footer, page title, ... Apart from those static parts, the template provides one or more **placeholders** that can be filled out specifically for each page inheriting from this template.

On this page, we'll take a look at how C3S supports multi-level page templating.

## Defining a new template

Just as pages, templates are defined within `c3s.json`. A basic template contains a `name` and a `contents` field:

```json
"templates": [
    {
        "name": "base",
        "contents": "templates/base.ftl"
    }
]
```

The contents of a typical template could look like this:

```ftl
<!doctype html>
<html>
    <head>
        <title>${site.name}</title>
    </head>
    <body>
        <ul>
            <#list site.pages as page>
                <li><a href="/${page.friendlyUrl}">${page.name}</a></li>
            </#list>
        </ul>
        <h1>${request.page.name}</h1>
        ${inserts.body}
    </body>
</html>
```

In the example above, a navigation and page title is included in the template. These static components are generated using template variables that are automatically made available inside each page or template. For a full overview of these variables, check out the [Page variables](Page-variables) page.

Notice how, underneath the heading containing the page name, `{inserts.body}` is included. This is in fact a placeholder that can be replaced on a per-page basis. In the next paragraph, you'll find out how to do this.

## Use a page template

A page defined inside `c3s.json` can use a template using the (surprise!) `template` field. Apart from defining which template is to be used, the page should also decide how the placeholders should be replaced. For example:

```json
{
    "name": "UB33 Music",

    "templates": [
        {
            "name": "base",
            "contents": "templates/base.ftl"
        }
    ],

    "pages": [
        {
            "friendlyUrl": "home",
            "name": "Home",
            "template": "base",
            "inserts": {
                "body": "pages/home.ftl"
            }
        }
    ]
}
```

Notice how, instead of referencing a `content` file, the Home page now uses the `template` field to reference the `base` template.