It is typical for [templates](Page-templating) in a website to reference static resources such as images, stylesheets and Javascripts. In this page, we explain where these resource should reside and how to reference them from pages and templates.

## The assets folder

In C3S, all static resources **must** reside under an `assets` root folder, which should be on the same level as `c3s.json`. Inside that folder you can include subfolders for CSS, Javascripts or whatever static resources your site's theme exists of.

Let's take a look at the folder structure for the [C3S Quickstart](https://github.com/limburgie/c3s-quickstart-site) site:

```
site/
├─ assets/
├─── css/
├───── style.css
├─ pages/
├─── home.ftl
├─── news.ftl
├─ templates/
├─── main.ftl
├─ c3s.json
```

As you can see, `style.css` resides in `assets/css` relatively to the `c3s.json` file.

## Referencing assets

If you need to reference static resources from a page or template, it is recommended to use absolute URLs:

```ftl
<!doctype html>
<html>
<head>
    <title>${site.name}</title>
    <link href="/assets/css/style.css" rel="stylesheet">
</head>
<body>
    ...
</body>
</html>
```

When referencing assets from other assets, it is of course better to use relative URLs. E.g. when referencing images from a CSS file:

```css
header {
    background: url("../img/bg-primary-green.jpg") no-repeat;
    background-size: cover;
    padding: 2rem 0;
    position: relative;
}
```

## Caching

Static resources are by default cached for 1 hour. During development, it is recommended to disable the cache inside the browser so you can immediately verify your changes. It is currently not possible to configure or disable the asset cache in C3S using configuration.