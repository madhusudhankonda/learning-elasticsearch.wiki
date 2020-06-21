## Overview

Elasticsearch has come a long way positioning itself as a market leader in analytics. So far we've looked at searching for the documents from a given corpus of documents. Analytics is taking a step back and looking at the data from a very high level to draw conclusions about it. 

Aggregations in Elasticsearch primarily fall into four categories:
* Metrics
* Buckets
* Pipelines
* Matrix

We use `_search` endpoint for aggregations too, however we use a new object in the DSL called `aggs` short for `aggregations` (you can use either of them):

```
// aggs is the key word (or aggregations if you prefer)
GET covid/_search
{
  "aggs": {
    "NAME": {
      "AGG_TYPE": {}
    }
  }
}
```
The NAME field is a user-defined name so you can give your aggregation a suitable name as deemed fit. The `AGG_TYPE` is what we need to provide the type of aggregation we are interested in. There are a handful types of AGG_TYPEs available in Elasticsearch, some provided below:

* avg - to calculate the average of a numeric field
* sum - to find the total sum of the value across the index
* min, max - minimum or maximum of the available values
* stats - a multi-valued aggregation which collates avg, sum, min, max and count in one go
* Cardinality - fetching count of unique values

We will look at Metric and Bucket Aggregations here.

We base our aggregations on our sample [Covid](https://github.com/madhusudhankonda/elasticsearch-first-steps/blob/master/datasets/covid-top10.json) data
## Metric Aggregations

These aggregations generate metrics such as sum, average, minimum, maximum, mean, mode on the given set of documents. 
### Average 
```
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "avg_deaths": {
      "avg": {
        "field": "deaths"
      }
    }
  }
}
```
### Sum
```
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "all_deaths": {
      "sum": {
        "field": "deaths"
      }
    }
  }
}
```
### Min and Max
```
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "max_critical": {
      "max": {
        "field": "critical"
      }
    }
  }
}

GET covid/_search
{
  "size": 0, 
  "aggs": {
    "min_cases": {
      "min": {
        "field": "cases"
      }
    }
  }
}
```
### All Stats

```
GET covid/_search
{
  "aggs": {
    "all_stats": {
      "stats": {
        "field": "deaths"
      }
    }
  }
}
```

### Cardinality

Cardinality returns the unique values for the set of documents, for eg in the following query, we expect to fetch list of countries (as our current dataset doesn't have much data, you may not see the obvious benefit - but try adding the data for various dates and check).
````
## cardinality
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "countries": {
      "cardinality": {
        "field": "country.keyword"
      }
    }
  }
}
// Returns 
 "aggregations" : {
    "countries" : {
      "value" : 10
    }
  }

// Do the same for date - we should receive only one date as we index the data on a single date!
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "date": {
      "cardinality": {
        "field": "date"
      }
    }
  }
}

// Unique date, as expected!
 "aggregations" : {
    "date" : {
      "value" : 1
    }
  }

````
### Top hits
```
## tophits
GET covid/_search
{
  "aggs": {
    "mytophits": {
      "terms": {
        "field": "deaths",
        "size": 10
      },
      "aggs": {
        "tops": {
          "top_hits": {
            "sort": [{
              "deaths":"asc"
                }
              ],
              "_source": {
                "includes": "country"
            }
          }
        }
      }
    }
  }
}
```

## Bucket Aggregations

Bucketing is a process of collecting data into interval buckets. For example, a survey of adult groups according to their age bracket (20-30, 31-40,41-50, and so on) or movies according to the review ratings or number of new houses constructed per month, etc.

There are at least two dozens of these aggregations out of the box, few below:

* Histogram
* IP Range
* Range 
* Terms
* Filter
and so on

### Histogram
The Histogram creates a bucket on a numerical value by going over all the documents. For example, we wish to categorize all the titles based on their ratings (0.5 increments), we wish to create

```
GET covid/_search
{
  "size": 0,
  "aggs": {
    "his": {
      "histogram": {
        "field": "deaths",
        "interval": 5000,
        "min_doc_count": 1
      }
    }
  }
}
// Response
"aggregations" : {
    "his" : {
      "buckets" : [
        {
          "key" : 0.0,
          "doc_count" : 1
        },
        {
          "key" : 5000.0,
          "doc_count" : 3
        },
        {
          "key" : 10000.0,
          "doc_count" : 1
        },
        {
          "key" : 25000.0,
          "doc_count" : 2
        },
        {
          "key" : 30000.0,
          "doc_count" : 2
        },
        {
          "key" : 80000.0,
          "doc_count" : 1
        }
      ]
    }
  }

#Rating Histogram for Books
GET books/_search
{
  "aggs": {
    "rating_histogram": {
      "histogram": {
        "field": "amazon_rating",
        "interval": 0.5
      }
    }
  }
}

//Response:
 "aggregations" : {
    "rating_histogram" : {
      "buckets" : [
        {
          "key" : 3.5,
          "doc_count" : 1
        },
        {
          "key" : 4.0,
          "doc_count" : 5
        },
        {
          "key" : 4.5,
          "doc_count" : 3
        }
      ]
    }
  }
```
### Range Bucketing

Here we can define a set of buckets based on pre-defined ranges. 

For example, should we wish to segregate the covid deaths into various categories of our own choice for example deaths up to 5000, 5000-25000, 25000-50000, 50000-100000, we can define those ranges using this type. Follow the example below:

```
## Range bucket
GET covid/_search
{
  "size": 0, 
  "aggs": {
    "range": {
      "range": {
        "field": "deaths",
        "ranges": [
          {"to": 5000},
          {"from": 5000,"to": 10000},
          {"from": 10000,"to": 20000},
          {"from": 20000,"to": 50000},
          {"from": 50000}
        ]
      }
    }
  }
}

// Response:
"aggregations" : {
    "range" : {
      "buckets" : [
        {
          "key" : "*-5000.0",
          "to" : 5000.0,
          "doc_count" : 1
        },
        {
          "key" : "5000.0-10000.0",
          "from" : 5000.0,
          "to" : 10000.0,
          "doc_count" : 3
        },
        {
          "key" : "10000.0-20000.0",
          "from" : 10000.0,
          "to" : 20000.0,
          "doc_count" : 1
        },
        {
          "key" : "20000.0-50000.0",
          "from" : 20000.0,
          "to" : 50000.0,
          "doc_count" : 4
        },
        {
          "key" : "50000.0-*",
          "from" : 50000.0,
          "doc_count" : 1
        }
      ]
    }
  }
}
```
