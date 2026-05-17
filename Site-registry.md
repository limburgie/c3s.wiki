C3S was built to serve multiple sites at the same time. It has a built-in virtual host mapper that maps domain names to site locations. This page explains how to set up multiple sites and shows the different ways in which this mapping can be configured.

## Configure multiple sites

C3S stores the mappings of your site in a so-called site registry. There are different implementations of the site registry, but the default one is the **local site registry**. In this implementation, you define your mappings inside the `application.yml` file that you put next to your `c3s.jar` executable when [installing C3S](Install-and-set-up-C3S).

The 

```yaml
c3s.siteconnectionregistry:
  type: LOCAL
  www.my-website-a.com:
    name: My Website A
    type: WEB_SERVER
    ...
  www.my-website-b.com:
    name: My Website B
    type: S3
  ...
```

Each site defines its own properties. The required properties depend on the type (`WEB_SERVER` vs `S3`), see below for a full overview.

Because each C3S site should be mapped via a domain name, this domain name has to be specified in the name of each property. Also, make sure to define each site configuration under the `c3s.siteconnectionregistry` prefix. Restart the `c3s.jar` for the changes to be affected.

## Site registry database

Configuring properties inside the `application.yml` has two downsides: 

* You have to change the `application.yml` on the server.
* You have to restart the `c3s.jar` each time you add a new site mapping.

To circumvent these problems, C3S also provides a **database implementation** of the site registry. This implementation stores all site mappings inside a relational database instead of the `application.yml`.

You must configure the database implementation inside the `application.yml`:

```yml
c3s.siteconnectionregistry:
  type: DATABASE

spring:
  datasource:
    url: jdbc:mysql://localhost/c3s
    username: c3s
    password: c3s
    driver-class-name=com.mysql.jdbc.Driver
  jpa.hibernate.ddl-auto=update
```

So first set up C3S to use the database registry instead of the local (property based) registry. After that, set up the database connection properties where the mappings should be stored. C3S currently only supports MySQL.

Now restart `c3s.jar`. At startup, C3S will have created a table called `site_connection` that you can fill with the same properties as the `application.yml` above. Again, the required properties depend on the type (`WEB_SERVER` vs `S3`), see below for a full overview.

After you've moved your site mappings from `application.yml` into this database table, your site should work as before. From now on, you can add new site mappings without having to restart C3S!

## Site asset store types

Currently C3S supports 2 asset store types:
* `WEB_SERVER`: retrieves site assets from the local filesystem or from an (HTTP-only) file server.
* `S3`: retrieves site assets from an S3 bucket.

The properties that need to be specified above depend on the selected asset store type.

### Web server asset store

This is the ideal option for local development of a site. In this case the configuration is as follows:

```application.yml
c3s.siteconnectionregistry:
  # Local path
  www.example-local.com:
    name: My Website (Local)
    type: WEB_SERVER
    url: file:///Users/johndoe/Projects/my-website
  # Remote path
  www.example-http.com:
    name: My Website (HTTP)
    type: WEB_SERVER
    url: http://users.sites.com/johndoe/my-website
```

In both cases, the `url` should point to the location of the `c3s.json` file.

### S3 asset store

This is the recommended option for production use. In this case, the site assets are stored in an S3 bucket. Currently, both AWS and Digital Ocean are supported. With this option, make sure to also include the `principal` (access key) and `secret` (secret key) properties.

```application.yml
c3s.siteconnectionregistry:
  # AWS
  www.example-aws.com:
    name: My Website (AWS)
    type: S3
    url: s3://s3.<region>.amazonaws.com/<bucket>/<optional-path>/
    principal: XXX
    secret: XXX
  # Remote path
  www.example-do.com:
    name: My Website (DO)
    type: S3
    url: s3://<region>.digitaloceanspaces.com/<bucket>/<optional-path>/
    principal: XXX
    secret: XXX
```

Make sure to use the correct `url` format (the one that includes the region). Otherwise, the connection might fail. The access key and secret key only need read access to the bucket.

## Asset store cache

Files that C3S retrieves from an asset store can be cached. The cache can be enabled in `application.yml`:

```yml
c3s.siteassetstore.cache:
  enabled: true
  max-entries: 10000
  webhook:
    secret: XXX
```

Assets are cached indefinitely and can be purged by sending a `POST` request to `http(s)://<virtual-host>/cache/siteassetstore/invalidate` with the Bearer `secret` that is configured in `application.yml`.