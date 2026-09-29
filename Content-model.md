The content model in C3S represents and abstracts fields from the underlying [content provider](Content-repositories). Examples are simple text fields, rich text fields, geolocation fields, date fields, ... Each field definition inside the content model has its own properties and utility methods. E.g. the date field allows you to easily format the date value to text based on a date format.

This page lists all available field types in C3S and specifies how to use them when rendering the result of [content queries](Query-builder). When performing such a query, one or more content items are returned. The examples below always start from such content item.

## Text field

Simply call `getText(fieldName)` on the content item to retrieve the text value for the given field.

```ftl
${contentItem.getText("title")}
```

## Rich text field

Call `getRichText(fieldName)` to return a `RichTextField` object. From this object, you can retrieve the raw HTML or you can smartly abbreviate the HTML-stripped contents on a number of characters (without cutting of words):

```ftl
<#assign body = contentItem.getRichText("body")>
${body.html}                 <#-- returns e.g. "<p>This alinea counts 33 characters.</p>" -->
${body.abbreviate(20)}       <#-- returns "This alinea counts..."
```

## Boolean

Call `getBoolean(fieldName)` to return a boolean to be directly used in conditionals.

```ftl
<#if contentItem.getBoolean("active")>
    ${contentItem.getText("name")
</#if>
```

## Image

Call `getImage(fieldName)` to return an `ImageField` object. From this object, you can retrieve the image's URL or its alternative text:

```ftl
<#assign image = contentItem.getImage("banner")>
<img src="${image.url}" alt="${image.alt}"/>
```

## Date

Call `getDate(fieldName)` to return a `DateField` object. Then use one of the `format` functions to convert the date to a text based value, using the default locale or a custom locale, with or without timestamp:

```ftl
<#assign publishDate = contentItem.getDate("published_at")>
Published on <em>${publishDate.format("dd/MM/yyyy")}</em>
Published at <em>${publishDate.format("HH:mm").withTimeZone("Europe/Brussels")}</em>
Gepubliceerd op <em>${publishDate.format("EEEE d MMMM yyyy 'om' HH'u'mm").withLocale("nl_BE")}</em>
```

Notice that you can configure [location settings](Location-settings) so you don't need to configure a custom locale or time zone for each date retrieval.

## Number

Call `getNumber(fieldName)` to return a `NumberField` object. Then use one of the `format` functions to convert the number to a text based value, using the default locale or a custom locale, with or without decimals:

```ftl
<#assign percentage = contentItem.getNumber("pct")>
Progress: ${percentage.format("0")}%                            <#-- returns e.g. "54" -->
Progress: ${percentage.format("00.0#")}                         <#-- returns e.g. "54.34" or "54.6" -->
Voortgang: ${percentage.format("00.00").withLocale("nl_BE")}    <#-- returns e.g. "54,34" -->
```

Notice that you can configure [location settings](Location-settings) so you don't need to configure a custom locale or time zone for each number retrieval.

## WebLink

Call `getWebLink(fieldName)` to return a `WebLink` object. After that you can retrieve its URL:

```ftl
<#assign link = contentItem.getWebLink("fb_link")>
<a href="${link.url}">Visit our Facebook page!</a>
```

## Geolocation

Call `getGeolocation(fieldName)` to return a `GeoLocationField` object. Then retrieve the longitude and latitude of this field, e.g. to be used inside a Google Maps script.

```ftl
<#assign address = contentItem.getGeolocation("home_address")>
<#assign lat = address.latitude>
<#assign lon = address.longitude>
<iframe width="100%" height="450" frameborder="0" style="border:0; margin-bottom: 10px" allowfullscreen
    src="https://www.google.com/maps/embed/v1/place?key=XXX&amp;q=${lat},${lon}&amp;zoom=16"></iframe>
```

## Asset

Call `getAsset(fieldName)` to return an `AssetLink` object. Besides its URL, all kinds of properties can be retrieved from an asset:

```ftl
<#assign doc = contentItem.getAsset("attachment")>
<a href="${doc.url}">${doc.url}</a> (${link.extension}, ${link.size!?c}, ${link.type!}, ${link.filename!})
```

## Repeatable group

Call `getGroup(fieldName)` to return a repeatable field container inside your content item. From there on, you can proceed and retrieve properties of the elements of this field container.

```ftl
<#list contentItem.getGroup("testimonials") as testimonial>
    <blockquote>${testimonial.getText("body")}</blockquote>
    - ${testimonial.getText("name")}
</#list>
```

## Mixed content

Call `contentItem.getMixedContent("body")` to return the list of content blocks the editor defined inside the mixed content. Then check each content block's key to decide how to render the block.

```ftl
<#list contentItem.getMixedContent("body") as block>
    <#if block.key == "image">
        <p><img src="${block.image.finalUrl}" alt="${block.image.alt}"/></p>
    <#elseif block.key == "text">
        ${block.richText.html}
    </#if>
</#list>
```

## Reference

Call `getReference(fieldName)` to return the `ContentItem` object that was referenced. From there on, use any of the methods above to retrieve data from this content item.

```ftl
<#assign author = contentItem.getReference("author")>
${author.getText("firstName")}
```
