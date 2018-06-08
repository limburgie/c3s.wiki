C3S was built to serve multiple sites at the same time. It has a built-in virtual host mapper that maps domain names to site locations. This page explains how to set up multiple sites and shows the different ways in which this mapping can be configured.

## Configure multiple sites

C3S stores the mappings of your site in a so-called site registry. There are different implementations of the site registry, but the default and most intuitive one is the **local site registry**. In this implementation, you define your mappings inside the `application.properties` file that you put next to your `c3s.jar` executable when [installing C3S](Install-and-set-up-C3S):

```properties
c3s.local.registry.www.inrdiary.be.name=INR Diary
c3s.local.registry.www.inrdiary.be.type=WEB_SERVER
c3s.local.registry.www.inrdiary.be.id=http://users.telenet.be/limburgie/inr-diary

c3s.local.registry.www.rochus.be.name=St.-Rochus Zutendaal
c3s.local.registry.www.rochus.be.type=WEB_SERVER
c3s.local.registry.www.rochus.be.id=file:///Users/petermesotten/Web%20Factor/rochus/workspace/rochus-prismic
```

See how you need to define 3 properties for each mapping:
* `name`: The name of the site. This is just an identifier for the mapping and has no further meaning.
* `type`: The type of site you wish to map. Currently, only web servers (`WEB_SERVER`) are supported but this could change in the future.
* `id`: The folder in which the `c3s.json` file resides. Notice that this can be a local path or an external URL.

Because each C3S site should be mapped via a domain name, this domain name has to be specified in the name of each property. Also, make sure to prepend each property with the `c3s.local.registry.` prefix. Restart the `c3s.jar` for the changes to be affected.

## Site registry database

Configuring properties inside the `application.properties` has two downsides: 

* You have to restart the `c3s.jar` each time you add a new site mapping.
* You have to change the `application.properties` on the server.

To circumvent these problems, C3S also provides a **database implementation** of the site registry. This implementation stores all site mappings inside a relational database instead of the `application.properties`.

You must configure the database implementation inside the `application.properties`:

```properties
c3s.registry.type=DATABASE

spring.datasource.url=jdbc:mysql://localhost/c3s
spring.datasource.username=c3s
spring.datasource.password=c3s
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
```

So first set up C3S to use the database registry instead of the local (property based) registry. After that, set up the database connection properties where the mappings should be stored. At the moment, C3S only supports MySQL.

Now restart `c3s.jar`. At startup, C3S will have created a table called persisted_repository with, amongst others, the following columns:
* `name`: The name of the site. This is just an identifier for the mapping and has no further meaning.
* `type`: The type of site you wish to map. Currently, only web servers (`WEB_SERVER`) are supported but this could change in the future.
* `virtual_host`: The domain name you wish to map to the site (e.g. `www.inrdiary.be`).
* `connection_id`: The folder in which the `c3s.json` file resides. Notice that this can be a local path or an external URL.

After you've moved your site mappings from `application.properties` into this database table, your site should work as before. From now on, you can add new site mappings without having to restart C3S!