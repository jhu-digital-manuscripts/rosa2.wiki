## Introduction

JHU needs to be able to search more flexibly than allowed for by http://iiif.io/api/search/0.9/. In particular we need to be able to return canvases within a given manifest or collection which have certain characteristics.

In addition we need more powerful query capability.

## Integration with IIIF Presentation API

Just as in IIIF Search API resources indicate the JHIIIF Search service is available.

     {
      // ... the resource that the search service is associated with ...
      "service": {
        "@context": "CONTEXT_URI",
        "@id": "http://example.org/services/identifier/jhsearch",
        "profile": "PROFILE_URI"
      }
     }

h2. Search model

Set of fields.
Syntax.

h2. Making a query

MANIFEST_URI/jhsearch?q=(marginalia:earth & symbol:moon)&o=40&m=20

Parameters:
* q
* o
* m
* r

h2. Result

    {
      "@context":"http://iiif.io/api/presentation/2/context.json",
      "@id":"http://example.org/service/manifest/search?q=bird&motivation=painting",
      "@type":"JHSEARCH_RESULT",

      "matches": [
        {
     
        }
      ]
    }