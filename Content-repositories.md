The real power of C3S lies in the fact that it allows you to connect your website to a headless content repository where your authors can manage their content. This way, you as a developer can focus on site structure, while authors just focus on data.

In this page we explain how to connect to such content repository and what the different options are.

## Supported content repositories

Currently C3S supports 3 headless content repositories:

* [Prismic.io](https://prismic.io)
* [Contentful](https://www.contentful.com)
* [GraphCms](https://graphcms.com)

All supported repositories have a free and a commercial tier. For small to medium sized websites, the free tier of these products is more than enough.

## Which content repository to use?

It is up to you, really. It is not my intention to compare these products side by side. In my own experience, Prismic.io is easier to start with and a tiny bit more user friendly for your authors to work with. Contentful offers more advanced functions such as field validation and an input API. GraphCms is somewhere in between. Just give all three of them a try to decide what's the best option for your website (and your authors). 

## Connect to a content repository

C3S offers a generic [content API](Content-API) that can query the content repository for its contents. In order for this to work, you must of course tell C3S where to find this content repository and how to connect to it. All of this is done in `c3s.json` by means of the `contentRepositoryConnection` field. This field has 3 properties:

* `type`: repository type to connect to. Should be `CONTENTFUL`, `PRISMIC` or `GRAPHCMS`.
* `repositoryId`: identifier of the repository or space to connect to.
* `accessToken`: secret token needed to connect to the repository or space.

Let's take a look at how this configuration should look like for the different repository types.

### Connect to Prismic.io

For Prismic.io, the `repositoryId` is the **Java API endpoint**. You can find this endpoint inside _Settings > Api & Security_ of your repository. Make sure to take the Java endpoint and not the Javascript endpoint (click the Java coffee icon for that purpose).

In Prismic, you have the option to make your repository public or private. Public repositories (the default in the free tier) don't require an `accessToken`.

```json
{
    "name": "Sample public Prismic.io site",

    "contentRepositoryConnection": {
        "type": "PRISMIC",
        "repositoryId": "https://c3s-sample-content.cdn.prismic.io/api"
    }
}
```

When desired, you can make your repository private and acquire a valid access token from _Settings > Api & Security_. In that case, your configuration looks something like this:

```json
{
    "name": "Sample private Prismic.io site",

    "contentRepositoryConnection": {
        "type": "PRISMIC",
        "repositoryId": "https://c3s-sample-content.cdn.prismic.io/api",
        "accessToken": "MC5Xd2V5ZVNFQUFNY0xuVHhQ.N2Hvv73vv71h77-977-977-9EyHvv73vv71b77-977-9Mu-_vQfvv73vv73vv73vv73vv71S77-9GjkzWu-_ve-_vSA"
    }
}
```

### Connect to Contentful

For Contentful, the `repositoryId` is the **Space ID** of your space. The `accessToken` is the **Content Delivery API - access token** of the space. You can find both keys in the "Space settings" of your space.

```json
{
    "name": "Sample Contentful site",

    "contentRepositoryConnection": {
        "type": "CONTENTFUL",
        "repositoryId": "az9yg7d257li",
        "accessToken": "5a29a51675e31d9ffc52b6fbfdd7511d1a367573a9d0e3e0d91145f18217983c"
    }
}
```

Note that in the case of Contentful, the `accessToken` is always mandatory, even if you're using the free tier.

### Connect to GraphCms

For GraphCms, the `repositoryId` is the endpoint URL. You can find this endpoint on the dashboard of your GraphCms instance. You also have to create a permanent auth token in the Settings. This auth token will serve as the `accessToken` for your configuration.

```json
{
    "name": "Sample GraphCms site",

    "contentRepositoryConnection": {
        "type": "GRAPHCMS",
        "repositoryId": "https://api-euwest.graphcms.com/v1/cjjtnn33q004g01bu85e3bmlj/master",
        "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ2ZXJzaW9uIjoxLCJ0b2tlbklkIjoiOGY5ZTJkNzUtZDU3NC00NDlmLWIwY2MtZTdiZmZjYjIwNjBkIn0.TFb7xerfiIr9zfOdyWv7avwcaaN2_tcEgv13YzX90GU"
    }
}
```