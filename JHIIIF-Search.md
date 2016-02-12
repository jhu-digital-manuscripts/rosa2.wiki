## Introduction

JHU needs to be able to search more flexibly than allowed for by http://iiif.io/api/search/0.9/. In particular we need to be able to return canvases within a given manifest or collection which have certain characteristics.

In addition we need more powerful query capability.

## Integration with IIIF Presentation API

Just as in IIIF Search API resources indicate the JHIIIF Search service is available.

    {
      "service": {
        "@context": "http://manuscriptlib.org/api/jhiiif/search/context.json",
        "@id": "http://example.org/manifest/name/jhsearch",
        "profile": "http://manuscriptlib.org/api/jhiiif/search/profile"
      }
    }

## Search model

Each object is indexed as a set of fields.
A query returns objects that match unions and intersections of these fields.

### Standard fields

| Field | Type | Cardinality | Description | 
| --- | --- | --- | --- |
| object_id | URI | 1 | URI of matched presentation API object |
| object_type | URI | 1 | Type of matched object |
| collection_id | URI | 0-* | URI of collection containing object |
| manifest_id | URI | 0-* | URI of manifest containing object |

### AoR fields for canvas objects

| Field | Type | Cardinality | Description | 
| --- | --- | --- | --- |
| marginalia | Text | 0-* | Transcription of marginalia, translation of transcription, referenced text |
| symbol | URI | 0-* | symbol id|
| drawing | URI | 0-* | drawing id|
| numeral | Text | 0-* | number and referenced text|
| mark | URI  and Text| 0-* | mark id and referenced text |
| errata | Text| 0-* | correction and referenced text |
| underline | URI and Text| 0-* | underlined text |

### Syntax
 Grammar:
 * Query -> Term | "(" Query Operation Query ")"
 * Operation -> "&" | "|"
 * Term -> Field ~ ":" Value
 * Field -> [\w_-]+ (letters, _, -)
 * Value -> "'" ~ .* ~ "'" (backslash is escape character)

_Grammar_:

* **Query** - a query can be a term or phrase, where a phrase consists of two queries with a known relationship, defined by an operation. A query phrase must be surrounded by parenthesis
    * Term
    * `(QUERY OPERATION QUERY)`
* **Operation** - relationship between two queries. This relationship is boolean in nature and can be  AND or OR.
    * `&` - AND operator
    * `|` - OR operator
* **Term** - a possible value of a query, a term consists of a search field and some string value to search
    * `FIELD:VALUE`
* **Field** - a search field recognized by the search service, used to narrow search results. Valid characters include any letter, lower case or upper case, underscore, and hyphen
    * [\w_-]+
* **Value** - a word or phrase to search for. All characters are valid. The Value should be surrounded by single quotes. Any other single quotes (or apostrophe) should be escaped.
    * "" ~.*~ ""

The following characters MUST be escaped in the value: 

* `+ | " ( ) ' \ - *`
* `*` does not need to be escaped if it appears as the last character in the value.
* `-` does not need to be escaped if it appears after first character in the value. Appearance as the first character MUST be escaped.
 
Examples
  * title:'pig cow'
  * title:'"cows are great" + pig'
  * (title:'cow' & manifest_id:'http://example.org/manifest/name/')

Values interpretation depends on field.
Text fields support lucene query syntax: [https://lucene.apache.org/core/5_2_1/queryparser/org/apache/lucene/queryparser/simple/SimpleQueryParser.html]

Degrades into...

## Making a query

PRESENTATION_OBJECT_URI/jhsearch?q=(marginalia:earth & symbol:moon)&o=40&m=20

Example: `http://example.org/iiif/FarmAnimals/manifest/jhsearch?q=cow&o=40&m=20`

Parameters:
* **q** : query (need to describe query syntax?)
* **o** : (OPTIONAL) offset position of the first match which the search service should return in the list of total results.
* **m** : (OPTIONAL) number of matches which the search service will return per results page.
* **r** : (OPTIONAL) resume token to resume a search.

## Search Result

``` javascript
    {
      "@context": "http://manuscriptlib.org/api/jhiiif/search/context.json",
      "@id": "http://example.org/service/manifest/jhsearch?q=cow",
      "@type": "jh:SearchResult",
      "total": "300",
      "offset": 40,
      "max_matches": 20,
      "resume": "opaque string",
      "query": "cow",
      "matches": [
        { 
          "context": "<B>Cows</B> are a noble and beautiful creatures.",
          "object": {
             "@id": "http://example.org/service/canvas/3",
             "@type": "sc:Canvas",
             "label": "Page 3",
          },
          "manifest": {
             "@id": "http://example.org/service/manifest",
             "label": "Big Book of Cows" 
           }
        }, ... more matches ...
      ]
    }
```
* **total** : total number of results in the search. The returned matches does not have to be equal to this number if the matches are paged.
* **offset** : starting index of the current search page within the total result list.
* **max_matches** : results returned per page.
* **resume** : resume token that can be used to resume this search if the results are paged.
* **query** : the query (as a string) that was searched to generate these results
* **matches** : array of search matches
  * **context** : contains HTML context that may include highlighting of query 
  * **object** : a reference to the object on which this match was found
  * **manifest** : (OPTIONAL) a reference to the manifest that the matched object
  
IIIF Reference contains enough information about a IIIF Presentation object to display in a useful way. It contains the following data
  * **@id** : URI uniquely identifying the IIIF Presentation object that can be used to retreive the full object
  * **@type** : object type (sc:Canvas|sc:Manifest|sc:Collection|sc:Annotation|JHIIIF_SEARCH_RESULT)
  * **label** : human readable label to display to the user (simple string or HTML?)


## Search Service info request

Metadata about available search fields...