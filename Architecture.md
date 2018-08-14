C3S effectively decouples page structure from dynamically managed content. The architecture schema below shows the different steps from a client requesting a page to C3S providing the result:

![C3S architecture](https://prismic-io.s3.amazonaws.com/c3s-quickstart%2F63720b3f-185a-4cab-9152-dd0885deb165_c3s-architecture.png)

1. Client requests a page for a site, managed by C3S.
2. C3S queries the [site registry](Site-registry) for the location of the site and it reads the `c3s.json` from this site.
3. C3S retrieves the [page information](Define-pages). If necessary, it assembles the page with its [template](Page-templating) and it handles any [request parameters](Request-parameters).
4. It then executes all [content queries](Content-API) in the page contents.
5. The [content repository](Content-repositories) returns the results for those queries.
6. The page is now ready to be served to the client.