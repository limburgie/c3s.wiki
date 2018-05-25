As soon as we've connected C3S to a valid [content repository](Content-repositories), we can go ahead and query this repository for including dynamic content in our website. All supported [content repositories](Content-repositories) have their own API for querying content. However, the underlying data model of these repositories is very similar. That's why C3S provides a **repository-agnostic wrapper API** for executing all kinds of content related queries.

## Getting started with the content API 

C3S' content API was implemented using the [builder pattern](https://en.wikipedia.org/wiki/Builder_pattern). 

## Accessing the native API

If, for some reason, you would still need to call the native underlying API of either of the support content repositories, you can do so by calling `nativeApi()` on the `api` object.

E.g. to retrieve the version of Prismic's Java SDK:

```ftl
${api.nativeApi().version}
```