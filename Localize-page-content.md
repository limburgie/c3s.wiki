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

## Show content in specific locale and/or time zone

When working with the content API, locale and time zone are automatically based on the

```freemarker
<#-- No specific locale or time zone is used, so "Monday 1 January 16:00" is displayed -->
${api.query("event").getDate("eventDate").format("EEEE d MMMM HH':'mm")}

<#-- A specific locale is used, so "maandag 1 januari 16:00" is displayed -->
${api.query("event").getDate("eventDate").format("EEEE d MMMM HH':'mm").withLocale("nl_BE")}

<#-- A specific time zone is used, so "Monday 1 January 17:00" is displayed -->
${api.query("event").getDate("eventDate").format("EEEE d MMMM HH':'mm").withTimeZone("Europe/Brussels")}
```

## Translatable labels

If you're running a multilingual website, not only your dynamic content is translated but also several "hard-coded" phrases and labels across different pages.

In C3S you can define translatable labels by creating language bundle files inside an `i18n` folder of your base path:

```
site/
├─ assets/
├─── ...
├─ i18n/
├─── i18n.properties
├─── i18n_nl_BE.properties
├─── i18n_fr.properties
├─ pages/
├─── ...
├─ templates/
├─── ...
├─ c3s.json
````

The names of these resource bundle files always have to start with `i18n`, optionally followed by a locale (language only or language + country) and with the `.properties` extension.

The contents of these files look like this:

```properties
choose-your-language=Choose your language
hello-x=Hello, {0}!
```

Labels are translated inside the page based on the currently active locale. Use the `i18n` [page variable](Page-variables) to retrieve or format the translated value for a language key:

```html
${i18n["choose-your-language"]}
${i18n.get("choose-your-language")}
${i18n.format("hello-x", "Peter")}
```