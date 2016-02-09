## Introduction

JHU needs to be able to search more flexibly than allowed for by http://iiif.io/api/search/0.9/. In particular we need to be able to return canvases within a given manifest or collection which have certain characteristics.

In addition we need more powerful query capability.

## Integration with IIIF Presentation API

Just as in IIIF Search API resources indicate the JHIIIF Search service is available.

    {
      "service": {
        "@context": "JHIIIF_SEARCH_CONTEXT_URI",
        "@id": "http://example.org/manifest/name/jhsearch",
        "profile": "JHIIIF_SEARCH_PROFILE_URI"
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

Degrades into...

## Making a query

PRESENTATION_OBJECT_URI/jhsearch?q=(marginalia:earth & symbol:moon)&o=40&m=20

Parameters:
* q: query
* o: Optional position of the first match which the search service should return in the list of total results.
* m: Optional number of matches which the search service will return.
* r: Optional resume token to resume a search.

## Search Result
    {
      "@context":"http://iiif.io/api/presentation/2/context.json",
      "@id":"http://example.org/service/manifest/jhsearch?q=cow",
      "@type":"JHIIIF_SEARCH_RESULT",
      "total": "300",
      "resume:" "0x23234213423",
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

## Search Service info request

Metadata about available search fields...