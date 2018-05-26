As soon as we've connected C3S to a valid [content repository](Content-repositories), we can go ahead and query this repository for including dynamic content in our website. All supported [content repositories](Content-repositories) have their own API for querying content. However, the underlying data model of these repositories is very similar. That's why C3S provides a **repository-agnostic wrapper API** for executing all kinds of content related queries.

## Getting started with the content API 

C3S' content API exists of a content model and a query builder. Basically, you first query the repository for one or more of its content items using the query builder. After that, you get the necessary field(s) of the returned content items using the content model.

In its most basic form, it looks something like this:

```ftl
<ul>
<#list api.query("reference").findAll() as reference>
    <li>${reference.getText("name")}</li>
</#list>
</ul>
```

For a full reference, check out the dedicated Wiki pages of the [query builder](Query-builder) and the [content model](Content-model).

## Accessing the native API

If, for some reason, you would still need to call the native underlying API of either of the support content repositories, you can do so by calling `nativeApi()` on the `api` object.

E.g. to retrieve the version of Prismic's Java SDK:

```ftl
${api.nativeApi().version}
```