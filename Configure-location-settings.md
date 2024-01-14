C3S supports page and content [localization](Localization). But even if your website is unilingual, your website usually targets a specific audience for a specific location in a specific time zone, with content in a specific locale.

Setting specific location settings serves several purposes:
* Locale and time zone are are used for translating date and time representations to text.
* Locales are also used for creating language specific URLs for pages.

## Configure a time zone

Configuring a valid time zone in `c3s.json` simplifies the translation of times to the correct timezone. Simply configure the time zone that you want the site to use (basically where your site visitors are coming from).

```json
{
    "locationSettings": {
        "timeZone": "Europe/Brussels"
    }
}
```

It is currently not possible to configure multiple time zones nor is it possible for C3S to detect the time zone your visitor is coming from. If you don't specify any time zone, the default time zone will be `UTC`.

## Configure a unilingual site

If your site supports only one language, just add that single locale to the list of `locales` in `locationSettings`:

```json
{
    "locationSettings": {
        "locales": "nl_BE",
        "timeZone": "Europe/Brussels"
    }
}
```

Always use the full locale (language + country) in the right Java based locale notation: language in lowercase + underscore + country in uppercase.

When working with a unilingual site, your page URLs will never contain a language prefix. If you add a language prefix manually to the url, it will give an error because it will not recognize the page.

You can also choose to set no locale. In that case, `en_US` is assumed as the default locale.

## Configure a multilingual site

If your website should support multiple locales, then specify all supported locales in `c3s.json`:

```json
{
    "locationSettings": {
        "locales": ["en_US", "nl_BE", "fr_FR"],
        "timeZone": "Europe/Brussels"
    }
}
```

Make sure to put the most general locale first in the list. You can specify as many locales as you like. Setting multiple locales has some implications in how page URLs are constructed and how C3S handles incoming requests.

### Request handling for multilingual sites

If C3S receives a page request for a multilingual site, it will first check if the URL that is requested contains a language prefix that matches with one of the defined locales in `c3s.json`. If that's the case, it will serve that page in the requested language.

```
/nl/news 
    -> return page News and set locale to nl_BE
```

If the requested URL has no language prefix, C3S will perform a redirect to the URL with a language prefix included. To decide which language to redirect to, C3S will perform two steps:

First, it tries to figure out the locales of the browser that sent the request. If the language of one of those locales matches the configured locales in `c3s.json`, then that language is redirected to.

```
/news 
    -> browser locales = nl,en 
    -> nl matches with nl_BE in c3s.json 
    -> redirect to /nl/news 
    -> return page News and set locale to nl_BE
```

If there are no browser locales or the browser locales don't match any language in `c3s.json`, then C3S will pick the locale that is first in the list in `c3s.json` as the designated language.

```
/news 
    -> browser locales = fr,it 
    -> no matches with locales in c3s.json
    -> pick first defined locale in c3s.json = en_US 
    -> redirect to /en/news 
    -> return page News and set locale to en_US
```

### Match with repository settings

If you're using Prismic as [content repository](Content-repositories), make sure to use the **exact same** locales (including the country) in the configuration settings. This is not necessary if your site only supports a single locale or if you don't have any locales defined.

Also, it is important when using uids or slugs that you have the exact same uid for each translation. Otherwise, switching languages when on an article detail page might not work as expected.