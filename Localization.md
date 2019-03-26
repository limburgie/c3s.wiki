C3S has built-in support for content localization. Of course, localization has to be enabled inside the [content repository](Content-repositories) first. Prismic.io supports content translations in their free plan, while Contentful and GraphCMS only include localization in their paid plans. Please consult the documentation for more information on this part.

## Language switcher URLs

To switch the language of your website, you have to create a URL with the following format:

```html
Language: <a href="/lang/nl_BE">NL</a> | <a href="/lang/en_US">EN</a>
```

A few remarks:
* Always use `/lang` as the prefix for your language URLs.
* Always use a full locale in the form `xx_YY` where `xx` is the language code and `YY` is the country code.

When a visitor clicks on this URL, a cookie named `C3S_LOCALE` will be set for the website containing the locale. The cookie is long-lived, which means that the language will be preserved if the visitor returns to the website at a later time. Don't forget to mention this cookie in your website's cookie policy!

## Get current language

The current language can be retrieved using the `request.locale` [page variable](Page-variables). This is a Java `java.util.Locale` object so its language, country and display name can easily be retrieved:

```html
The current language is ${request.locale.getDisplayName(request.locale)}.
<!-- The current language is Nederlands (België) -->
```

This can come in handy when marking the currently active language in your language picker.

## Translatable labels

In your 