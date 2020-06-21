## Overview

An Index is a logical grouping of data, backed up one or more shards. Each shard is an instance of Apache Lucene. 

Each index will have similar shapes of data - cars to have car documents, movies to have movie info, open_trades will have open trades data, outbound_flights will have all of the outbound flights, and so on.

Each index is composed of three pieces of configuration: settings, mappings, and aliases. 

Settings -> Shards and replicas
Mappings -> Define our schema, data types of each of the fields in a document
Aliases -> Alternate names given to an index

## Auto Creation

When you index a document afresh, Elasticsearch will automatically create an Index with appropriate settings and mappings and no aliases. 

```
PUT cars/_doc/1
{
  "make":"Maserati",
  "model":"GranTurismo Sport",
  "speed_mph":186
}
//Response
{
  "_index" : "cars",
  "_type" : "_doc",
  "_id" : "1",
  "_version" : 1,
  "result" : "created",
  "_shards" : {
    "total" : 2,
    "successful" : 2,
    "failed" : 0
  },
  "_seq_no" : 0,
  "_primary_term" : 1
}
```
You can fetch the more details about the cars index by issuing `GET cars` command in Kibana console.

Elasticsearch took the liberty of creating the schema, index settings by simply deducing from our first document. This works fine usually but we shouldn't rely on this mapping.

## Creating Upfront

We ideally should define the schema upfront (especially in Production) for the data that we are working with. 

```
PUT cars
{
 "settings":{
    "number_of_shards":2,
    "number_of_replicas":1
  }
}
```
## Deleting an Index
Deleting an index is a simple operation - be cautious if you are deleting in production:)

```
DELETE cars

// Response
{
  "acknowledged" : true
}
```

## Opening and Closing Indices

The closing of an index means that this index is disabled for search and indexing.

`POST cars/_close` and `POST cars/_open`

## Index Settings

* Dynamic Settings - live indices can be tweaked
* Static Settings - settings to be applied before instantiating the indices

## Templates

Templates allow creating multiple indices with a set of pre-defined settings. We use `_tempate` API for this purpose

```
// Create a template for all cars index - look at the index_pattern
PUT _template/cars_template
{
  "index_patterns": ["*cars*"],
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  }
}
```
Now that we have created a template for a pattern (`*cars*`), any index with name `cars` should have the above settings reflected automatically:

```
// create the index
PUT modern_cars

// Fetch the details of the index
GET modern_cars
// Response
{
  "modern_cars" : {
    "aliases" : { },
    "mappings" : { },
    "settings" : {
      "index" : {
        "creation_date" : "1589181155573",
        "number_of_shards" : "3",
        "number_of_replicas" : "1",
        "uuid" : "KIgeTmFCTJ2_oeFiPWEi5Q",
        "version" : {
          "created" : "7060299"
        },
        "provided_name" : "modern_cars"
      }
    }
  }
}
// notice the number_of_shards and replicas were automatically picked up form our template!
```
## Aliases

Alternate names given to indices. 

They are very useful for
* aggregating data from multiple indices for easy searching
* enabling zero downtime during re-indexing

Use `<index_name>/_alias/<alias_name>` format for creating an alias:
```
PUT vintage_cars/_alias/vintage_cars_alias1

// Or you can create single alias for all stash of cars
PUT *cars/_alias/all_cars

// now you can search against all_cars instead of 10 different individual aliases
```
## Aliases API 

Aliases API can perform multiple actions such as adding and removing aliases as well as removing an index:
```
POST /_aliases
{
    "actions" : [
        { "remove": { "index": "vintage_cars", "alias": "vintage_cars_alias" } },
        { "add":  { "index": "vintage_cars2", "alias": "vintage_cars_alias" } }
    ]
}
// here we remove an aliase vintage_cars_alias against vintage_cars and reassign it to new vintage_cars2
```
