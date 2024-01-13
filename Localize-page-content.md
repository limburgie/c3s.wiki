C3S has built-in support for content localization. Of course, localization has to be enabled inside the [content repository](Content-repositories) first. Prismic.io supports content translations in their free plan, while Contentful and GraphCMS only include localization in their paid plans. Please consult the documentation for more information on this part.

## Build auto-prefixed URLs

To build a localized URL in a page or template, you can use the `uri` [page variable](Page-variables).

```
<#-- 
   Make a URL of the page (or homepage) which is automatically prefixed with the current locale's language.
   If the site is unilingual, the URL is not prefixed with a locale
-->

${uri.of(page)}
${uri.ofIndex()}
```

## Get the current locale

The current language can be retrieved using the `request.locale` [page variable](Page-variables). This is a Java `java.util.Locale` object so its language, country and display name can easily be retrieved:

```html
The current language is ${request.locale.getDisplayName(request.locale)}.
<!-- The current language is Nederlands (België) -->
```

This can come in handy when marking the currently active language in e.g. language picker.

## Build a language picker

For a language picker, it is important to translate the URL of the current page into a different language. You can use a smart combination of [page variables](Page-variables) to create a simple language picker.

```ftl
<#if site.locales?size gt 1>
   <div class="dropdown>
      <a class="nav-link dropdown-toggle" href="#" data-bs-toggle="dropdown">
         ${request.locale.language?upper_case}
      </a>
      <div class="dropdown-menu">
         <#list site.locales as locale>
            <a class="dropdown-item <#if locale == request.locale>active</#if>" href="${uri.of(request.page, locale.language)}">
               ${locale.language?upper_case}
            </a>
         </#list>
      </div>
   </div>
</#if>
```

So first we check if the `site` has multiple `locales` (otherwise it is not very useful to show a language picker. Then we show the current locale's language on top of the dropdown using `request.locale`.

Inside the dropdown menu we loop over all `locales` in the `site`. For each locale we use `uri` to produce a URL of the current page (`request.page`) in the designated locale.

## Translatable labels

If you're running a multilingual website, not only your dynamic content is translated but also several "hard-coded" phrases and labels across different pages.

In C3S you can define translatable labels by creating language bundle files inside an `i18n` folder of your base path:

```
site/
├─ assets/
├─── ...
├─ i18n/
├─── i18n_en.properties
├─── i18n_nl.properties
├─ pages/
├─── ...
├─ templates/
├─── ...
├─ c3s.json
````

The names of these resource bundle files always have to start with `i18n`, followed by a locale (language only or language + country) and with the `.properties` extension.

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