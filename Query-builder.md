This page gives a full reference of the different options when building content queries in C3S. The examples given are in Java, so they can be used as is in the supported [templating engines](Templating-engines).

## Retrieve (all) content items by type

```java
api.query("reference").findAll()
```

Returns an empty list if no results are found.

## Retrieve maximum amount of results

```java
api.query("reference").findAll(5)
```

Returns a maximum of 5 results. Equal to `findAll(1, 5)`.

## Retrieve paginated results

```java
api.query("reference").findAll(2, 5)
```

Returns the 2nd page of maximum 5 results.

## Get only the first result

```java
api.query("reference").findFirst()
```

Returns `null` if no results are found.

## Order content items by text value

```java
api.query("reference").orderByAsc("name").findAll()
api.query("reference").orderByDesc("name").findAll()
```

Returns references ordered by the name (ascending or descending).

With Prismic.io you can chain orderings. With Contentful you cannot.

```java
// Prismic.io only
api.query("reference").orderByAsc("name").orderByDesc("amount").findAll()
```

## Filter results by text value

```java
api.query("reference").with("name", "Coca Cola").findAll()
```

Returns all references whose name is "Coca Cola". Filters can be chained:

```java
api.query("reference").with("name", "Coca Cola").with("type", "Consultancy").findAll()
```

## Date related filters

```java
api.query("reference").with("date", "2018-01-01").findAll()
api.query("reference").withDateToday("date").findAll()
```

Dates are queried just like text values. If you want to match today's date, you can use the short-hand `withDateToday` method.

You can also query date ranges, useful for e.g. listing past or upcoming events:

```java
api.query("event").withDateInPast("date", true).findAll()
api.query("event").withDateInFuture("date", true).findAll()
```

For these methods, the second parameter decides whether today's date is included. So `withDateInFuture("date", true)` includes all results from today, while `withDateInFuture("date", false)` includes all results from tomorrow.

## Retrieve the total result count

```java
api.query("reference").with("name", "Coca Cola").count()
```

## Retrieve shuffled results

```java
api.query("reference").shuffle().findAll(5)
```