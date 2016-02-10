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
| OBJECT_ID | URI | 1 | URI of matched presentation API object |
| OBJECT_TYPE | URI | 1 | Type of matched object |
| COLLECTION_ID | URI | 0-* | URI of collection containing object |
| MANIFEST_ID | URI | 0-* | URI of manifest containing object |

### Syntax
 Grammar:
 * Query -> Term | "(" Query Operation Query ")"
 * Operation -> "&" | "|"
 * Term -> Field ~ ":" Value
 * Field -> [\w_-]+ (letters, _, -)
 * Value -> "'" ~ .* ~ "'" (backslash is escape character)
 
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
      "@context":"http://manuscriptlib.org/api/jhiiif/search/context.json",
      "@id":"http://example.org/service/manifest/jhsearch?q=cow",
      "@type":"jh:SearchResult",
      "total": "300",
      "offset": 40,
      "max_matches": 20,
      "resume:" "opaque string",
      "query:" "cow",
      "matches": [
        { 
          "context": "<B>Cows</B> are a noble and beautiful creatures.",
          "object": {
             "@id": "http://example.org/service/canvas/3",
             "@type" "sc:Canvas",
             "label" "Page 3",
          },
          "manifest": {
             "@id": "http://example.org/service/manifest",
             "label": "Big Book of Cows" 
           },
        }, ... more matches ...
      ],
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