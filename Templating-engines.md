For writing page and template contents, you have the freedom to choose a templating engine of your preference. 

## Supported templating engines

Currently, C3S supports 3 different templating engines:

* [FreeMarker](https://freemarker.apache.org) (version 2.3)
* [Velocity](https://velocity.apache.org) (version 1.7)
* [Thymeleaf](https://www.thymeleaf.org) (version 2.1.6)

If you want to learn more about the syntax and expressions for one of the languages, please visit its respective documentation pages.

## Default templating engine

FreeMarker is the default templating engine for C3S. This means that, if no specific templating engine is configured inside the `c3s.json` file, C3S will assume that the page and template files are written in FreeMarker.

## Choose a different templating engine

To work with a different templating engine, add the `templateEngine` field to the root of the `c3s.json` file:

```json
{
    "name": "Site name",
    "templateEngine": "VELOCITY"
}
```

Possible values are:
* `FREEMARKER`: default value. Can be omitted.
* `VELOCITY`
* `THYMELEAF`