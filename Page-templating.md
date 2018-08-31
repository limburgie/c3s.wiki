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

A page defined inside `c3s.json` can link to a template using the (surprise!) `template` field. Apart from defining which template is to be used, the page should also decide how the template's placeholders should be replaced. For example:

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

Notice how, instead of referencing a `content` file, the Home page now uses the `template` field to reference the `base` template. Also, the page needs to define what content to replace the `${inserts.body}` placeholder with. In this case, the placeholder is replaced with the contents in the `home.ftl` file.

So in this case, `home.ftl` only represents the non-static part of the page. So it should not contain any `<html>` or `<body>` tags, but just the actual contents of the page, e.g.:

```html
<p>Welcome to our new homepage!!</p>
```

Together with the template, defined above, C3S will automatically merge this with the following page as a result:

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
        <p>Welcome to our new homepage!!</p>
    </body>
</html>
```

The same process can of course be repeated for other pages.

## Nested page templates

Page templates are extremely flexible, because they can inherit from each other as well. Suppose you want to provide 2 different templates for the UB33 band: one for album descriptions and one for tour descriptions. Both of these templates would however extend from the same base template, which contains the basic header and navigation components and static assets like stylesheets and Javascript.

In that case, you can let the album and tour templates extend from the base template in `c3s.json`:

```json
{
    "name": "UB33 Music",

    "templates": [
        {
            "name": "base",
            "contents": "templates/base.ftl"
        },
        {
            "name": "album",
            "extendsFrom": "base",
            "inserts": {
                "main": "templates/album.ftl"
            }
        },
        {
            "name": "tour",
            "extendsFrom": "base",
            "inserts": {
                "main": "templates/tour.ftl"
            }
        }
    ],

    "pages": [
        {
            "friendlyUrl": "crazy-horses",
            "name": "Crazy Horses",
            "template": "album",
            "inserts": {
                "body": "pages/albums/crazy-horses.ftl"
            }
        },
        {
            "friendlyUrl": "farrier-tour",
            "name": "Farrier Tour",
            "template": "tour",
            "inserts": {
                "body": "pages/tours/farrier-tour.ftl"
            }
        }
    ]
}
```

Notice how the `extendsFrom` field is used to let the `album` and `tour` templates inherit from the `base` template. These templates replace the `${inserts.main}` placeholder with a template file that on its turn exposes an `${inserts.body}` placeholder that is finally replaced in the actual pages using these templates.

Usually, it is a bad smell if you need deeply nested templates for your site. Using [Request parameters](Request-parameters) you can make normal pages more dynamic, because their contents can be rendered based on the values of those parameters. Most oftenly, this is a nice alternative to nesting templates.

## Include other pages

Sometimes it is useful to include other template files in an existing template file. This is especially useful when writing macros in [templating languages](Templating-languages) like FreeMarker and Velocity.

```freemarker
<#-- A macro in FreeMarker -->
<#macro hello name>
    Hello, ${name}!
</#macro>
```

```vm
#* A macro in Velocity *#
#macro (hello $name)
    Hello, $name!
#end
```

You can include such files using respectively the `<#include>` macro in FreeMarker or the `#parse` macro in Velocity. Beware always to point to an absolute path from your website's root:

```freemarker
<#-- Include a template file in FreeMarker -->
<#include "/includes/init.ftl">
```

```velocity
#* Include a template file in Velocity *#
#parse ("/includes/init.vm")
```