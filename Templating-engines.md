C3S is built to support multiple templating engines. Since version 1.6.0 however, only Freemarker remains supported.

## Default templating engine

FreeMarker is the default templating engine for C3S. This means that, if no specific templating engine is configured inside the `c3s.json` file, C3S will assume that the page and template files are written in FreeMarker.

## Choose a different templating engine

To work with a different templating engine, add the `templateEngine` field to the root of the `c3s.json` file:

```json
{
    "name": "Site name",
    "templateEngine": "XXX"
}
```

Possible values are:
* `FREEMARKER`: default value. Can be omitted.