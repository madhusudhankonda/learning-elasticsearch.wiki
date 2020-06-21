## Overview

Whenever we index a document, the text fields will go through something called the analysis phase. This is to make sure Elasticsaearh stores the data for fast and efficient searching when asked for. The same analysis process kicks in when the search query is invoked. 

Each Analyser is a module with three components glue together 
* Char Filters: zero or more char filters - strips/removes unwanted characters
* Tokenizers: exactly one tokenizer which splits the text into tokens (could be using whitespace or hyphens), may remove the punctuation, etc
* Token filters: Zero or one token filters are employed in each analyzer - the job is to process the token so to modify it - for example lowercase

Example: I love working on Elasticsearch for search :) => [i, love, working, on, elasticsearch, for, search]

There are a handful types of analyzers:

* Standard (default) Analyzer
* Simple Analyzer
* Stop Analyser
* Whitespace Analyser
* Keyword Analyser

and a few others 

## Standard Analyzer

The standard Analyzer is the default analyzer which is used for text fields if none is specified. 
It consists of
- No char filter
- A standard tokenizer
- Lower case token filter and stop filter (however, the stop token filter is disabled by default)

```
## Analyser
POST _analyze
{
  "text": ["Searching with Elaticsearch is simple !!!:)"],
  "analyzer": "standard"
}
// Response
"tokens" : [
    {
      "token" : "searching",
      "start_offset" : 0,
      "end_offset" : 9,
      "type" : "<ALPHANUM>",
      "position" : 0
    },
    {
      "token" : "with",
      "start_offset" : 10,
      "end_offset" : 14,
      "type" : "<ALPHANUM>",
      "position" : 1
    },
    {
      "token" : "elaticsearch",
      "start_offset" : 15,
      "end_offset" : 27,
      "type" : "<ALPHANUM>",
      "position" : 2
    },
    {
      "token" : "is",
      "start_offset" : 28,
      "end_offset" : 30,
      "type" : "<ALPHANUM>",
      "position" : 3
    },
    {
      "token" : "simple",
      "start_offset" : 31,
      "end_offset" : 37,
      "type" : "<ALPHANUM>",
      "position" : 4
    }
  ]
// [searching with elasticsearch is simple]
```
The response indicates [searching with elasticsearch is simple] that the text has been lowercased, all the punctuation and symbols were removed. 

## Simple Analyser
A simple analyzer breaks down the text whenever it encounters a non-letter. For example, if we have a word like El$sticsearch, it will be broken down into two worlds "El" and "sticsearch" as the $ is a non-letter.

Let's use the same API to apply simple analyzer (s1mple has a digit in it):
```
POST _analyze
{
  "text": ["Searching with Elaticsearch is s1mple !!!:)"],
  "analyzer": "simple"
}

// Response array: searching,with,elaticsearch,is,s,mple]
```
The last two words were a bit weird! Basically, the "s1mple" (which has digit 1) is a non-letter so a Simple Analyzer will break the word into tokens (internally it uses a letter-tokenizer!).

## Using Individual Components 

We can also test the text fields using various analyzers by using individual analyzer components, which are char filter, tokenizer, and token filters. This is extremely useful when building our own custom analyzers as we can predict the outcome before it is put into action.

Let's use a `stop` filter - a filter that removes words like a, the, with, an etc.
```
POST _analyze
{
  "text": ["Searching with Elaticsearch is simple !!!:)"],
  "tokenizer": "standard",
  "filter": ["stop","lowercase"]
}
// [searching elaticsearch simple]
```






