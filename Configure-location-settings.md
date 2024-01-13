C3S supports page and content [localization](Localization). But even if your website is unilingual, your website usually targets a specific audience for a specific location in a specific time zone, with content in a specific locale.

## Default location settings

By default, C3S assumes that the time zone is `UTC` (Greenwich time) and the locale is `en_US` (American English). When accessing content from the content repository, these defaults are used unless a specific locale and time zone is provided.

## Configure site-wide locale and time zone

Instead of setting the right locale and time zone for each date (or number) retrieval, the locale and time zone defaults can be configured inside the `c3s.json` by means of the `locationSettings` property:

```json
{
    "locationSettings": {
        "locale": "en_UK",
        "timeZone": "America/St_Johns"
    }
}
```

The configured `locale` in the `locationSettings` is used both for date and number representation and for accessing content.

## Match with repository settings

If you're using Prismic as [content repository](Content-repositories), make sure to set the locale to the **master language** configured in the repository settings!