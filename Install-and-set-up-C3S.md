In order to getting started with C3S, we have to go through a few steps:

1. Download the C3S Quickstart bundle
2. Configure a virtual host for your website
4. Start C3S
5. Define site pages
6. Create an account and a sample repository at Prismic.io
7. Query content from the repository in your site pages

## Download the C3S Quickstart bundle

Download the latest `c3s-quickstart.zip` bundle from https://github.com/limburgie/c3s/releases. 

Move the `c3s.jar` file into a dedicated folder and unpack it.

## Configure a virtual host for your website

Add the following to your `/etc/hosts` file:

```
127.0.0.1      www.c3s-quickstart.com
```

Also, inside the unpacked folder, update the last line of the `application.properties` file so that it reflects the location of the `site` folder for your local system, e.g.:

```properties
c3s.local.registry.www.c3s-quickstart.com.id=file:///Users/peter/sandbox/c3s-quickstart/site
```

## Start C3S

Start the application. Make sure you're using a JDK 1.8 or later.

```
$ cd /Users/peter/sandbox/c3s-quickstart
$ java -jar c3s.jar
```

You should now be able to access http://www.c3s-quickstart.com:8080 in your browser!

## Create an account and a sample repository with some content at Prismic.io

### Create a Prismic.io account and repository

1. Go to https://prismic.io/create.
2. Choose an email address and a password and click the "Create my repository" button.
3. Fill out your first and last name and choose a project name (alphanumerics only).
4. Choose the base language for your repository.

### Create your first Prismic.io content type

1. Click the button to create a custom content type.
2. Click "Repeatable Type", choose a name (e.g. "News") and click the "Create new custom type" button.
3. Drag over a "Key Text" field over from the list of field types on the right into the content type definition on the left.
4. Choose a field name (e.g. "Title") and click the "OK" button.
5. Click the "Save" button on the top right of the screen.

### Create your first Prismic.io content item

1. Click on the "Content" icon in the top left menu.
2. Click the "New" button on the right.
3. Fill out a value for your "Title" field and click the "Save" button in the top right corner.
4. Click the "Publish" button in the top right corner and acknowledge by clicking the green "Publish" button again.

## Query content from the repository in your site pages

### Configure the content repository

First, we need to configure our repository inside the `c3s.json` configuration file. Replace the `c3s-quickstart` prefix in the `repositoryId` with the alphanumeric repository name you chose in the previous step. If you forgot, check what's in the URL of your Prismic.io dashboard.

```json
"contentRepositoryConnection": {
    "type": "PRISMIC",
    "repositoryId": "https://your-repo-name.cdn.prismic.io/api"
},
```

### Query for content

Inside the `pages/news.ftl` page, Add the following piece of code:

```ftl
<#assign items = api.query("news").findAll(5)>
<ul>
<#list api.query("news").findAll() as item>
    <li>${item.getText("title")}</li>
</#list>
</ul>
```

Go to http://www.c3s-quickstart.com:8080/news and you should see the field value of the item you've just created!

## What's next?

We recommend that you follow allow with the documentation in the sidebar, so you can get a full grasp of the possibilities of C3S!