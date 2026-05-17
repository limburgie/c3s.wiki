C3S was built to serve multiple sites at the same time. It has a built-in virtual host mapper that maps domain names to site locations. This page explains how to set up multiple sites and shows the different ways in which this mapping can be configured.

## Site asset store types

C3S needs to bind a virtual host to a location where it can find the necessary site assets (c3s.json, page and template definitions, assets, ...). There are 2 supported site asset stores:
- `WEB_SERVER`: retrieves files from a local (file-based) or remote (HTTP-based) path.
- `S3`: retrieves site assets from an S3 bucket.

## Configure multiple sites

C3S stores the mappings of your site in a so-called site registry. There are different implementations of the site registry, but the default one is the **local site registry**. In this implementation, you define your mappings inside the `application.yml` file that you put next to your `c3s.jar` executable when [installing C3S](Install-and-set-up-C3S).

The 

```yml
c3s.siteconnectionregistry:
  type: LOCAL
  www.my-website.com:
    name: HTTP source
    type: WEB_SERVER
    url: file:///Users/johndoe/my-website
```

See how you need to define at least 3 properties for each mapping:
* `name`: The name of the site. This is just an identifier for the mapping and has no further meaning.
* `type`: The type of site you wish to map. C3S supports both web server hosts (`WEB_SERVER`) and S3 buckets (`S3`).
* `url`: The base location of the `c3s.json` file. In case of `WEB_SERVER` this can be a local path or an external URL.

Because each C3S site should be mapped via a domain name, this domain name has to be specified in the name of each property. Also, make sure to define each site configuration under the `c3s.siteconnectionregistry` prefix. Restart the `c3s.jar` for the changes to be affected.

## Site registry database

Configuring properties inside the `application.properties` has two downsides: 

* You have to change the `application.yml` on the server.
* You have to restart the `c3s.jar` each time you add a new site mapping.

To circumvent these problems, C3S also provides a **database implementation** of the site registry. This implementation stores all site mappings inside a relational database instead of the `application.properties`.

You must configure the database implementation inside the `application.properties`:

```properties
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

Now restart `c3s.jar`. At startup, C3S will have created a table called `site_connection` with, amongst others, the following columns:
* `name`: The name of the site. This is just an identifier for the mapping and has no further meaning.
* `type`: Either `WEB_SERVER` or `S3`.
* `virtual_host`: The domain name you wish to map to the site (e.g. `www.example-a.com`).
* `url`: The base path in which the `c3s.json` file resides.

After you've moved your site mappings from `application.yml` into this database table, your site should work as before. From now on, you can add new site mappings without having to restart C3S!