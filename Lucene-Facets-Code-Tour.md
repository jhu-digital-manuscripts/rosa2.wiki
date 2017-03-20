Github, 'search-facets-integration' branch (https://github.com/jhu-digital-manuscripts/rosa2/tree/search-facets-integration)
Proof of concept implementation of Lucene Facets in the Rosa search service showing simple 2 level facets with only category + value.

## Current Model

  * [RosaFacet](https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-search/rosa-search-model/src/main/java/rosa/search/model/RosaFacet.java) - has information about facet dimension, path, count
  * [SearchFacets](https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-search/rosa-search-model/src/main/java/rosa/search/model/SearchFacets.java) - container for a set of RosaFacets, has some utility methods for getting facets

## Indexing
The faceting starts with the Lucene index. The current way it is implemented has the facets stored in the same index as the search index. Facets are indexed in the same docs as the normal search fields. The current method of faceting lets the facets be stored inside the search index, but is limited to 2 level depth (category + value).

  * LuceneMapper.createDocuments(BookCollection, Book) 
    - **facets are stored as SortedSetDocValuesFacetField** (https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-search/rosa-search-core/src/main/java/rosa/search/core/BaseLuceneMapper.java#L183-L194)
    - does its usual thing but also indexes facets along side search fields
    - facets are calculated per page along side search fields (https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-iiif/rosa-iiif-presentation-core/src/main/java/rosa/iiif/presentation/core/jhsearch/JHSearchLuceneMapper.java#L101-L131)
    - more facets can/should be added here
    - WebsiteLuceneMapper would have to be updated in a similar way
    - can declare some facet fields as being multi-valued (https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-iiif/rosa-iiif-presentation-core/src/main/java/rosa/iiif/presentation/core/jhsearch/JHSearchLuceneMapper.java#L177-L180)

The indexing process is kicked off at build time in the LuceneSearchService classes. During the update phase, Lucene documents are created with both search fields and facet fields. Nothing more has to be added here for indexing, unless a different faceting scheme is used.

There is an alternate way to do faceted search in Lucene that requires the facets to be kept in a separate index, apart from the normal search index. This way supports deeply nested facets, which differs from the current implementation.

## Searching
There is a new method added, [SearchService#search(Query, SearchOptions, RosaFacet[])](https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-search/rosa-search-core/src/main/java/rosa/search/core/SearchService.java#L51). [{Impl}](https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-search/rosa-search-core/src/main/java/rosa/search/core/LuceneSearchService.java#L187-L296)

  * a search for the Query is done with facets returned along side the results
  * handles Rosa search Queries and search options the same way as the original search method, but allows a user to specify selected facets
  * no facets can be specified, in which case, top level facets are returned with the search results 
  * if facets are specified, the search is conducted for the query and results are drilled down to the applied facets
 
## Tests

  * [rosa.iiif.presentation.core.jhsearch.TestingLuceneFacets](https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-iiif/rosa-iiif-presentation-core/src/test/java/rosa/iiif/presentation/core/jhsearch/TestingLuceneFacets.java) - instantiates the SearchService and runs some simple searches
  * [rosa.iiif.presentation.core.jhsearch.FacetsExample](https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-iiif/rosa-iiif-presentation-core/src/test/java/rosa/iiif/presentation/core/jhsearch/FacetsExample.java) - sample code showing Lucene facets + search in one index
  * [rosa.iiif.presentation.core.jhsearch.SimpleFacetsExample](https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-iiif/rosa-iiif-presentation-core/src/test/java/rosa/iiif/presentation/core/jhsearch/SimpleFacetExample.java) - some sample code showing more faceting using a taxonomy index and drill sideways search

## HTTP Endpoint

* `JHSearchService#void handle_request()` - New argument accepted in this interface method: _String facets_. This string comes from the HTTP request itself and must be parsed. A [separate private method](https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-iiif/rosa-iiif-presentation-core/src/main/java/rosa/iiif/presentation/core/jhsearch/LuceneJHSearchService.java#L100-L146) handles facet requests. This method probably should be folded into the original `handle_request()` method to avoid code duplication.
* `LuceneJHSearchService` In the implementation of the JHSearchService, added methods for parsing the facet string from HTTP request (https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-iiif/rosa-iiif-presentation-core/src/main/java/rosa/iiif/presentation/core/jhsearch/LuceneJHSearchService.java#L205-L244).
* `JHSearchSerializer` - added code to serialize facets in HTTP response (https://github.com/jhu-digital-manuscripts/rosa2/blob/search-facets-integration/rosa-iiif/rosa-iiif-presentation-core/src/main/java/rosa/iiif/presentation/core/jhsearch/JHSearchSerializer.java#L177-L201)

This implementation is demonstrated in this the sample UI using JSTree: https://github.com/jhu-digital-manuscripts/rosa2/wiki/JSTree-Example


## Thoughts on Use
These facets could potentially be used to drive two different parts of the user interface: browsing through books and faceted search. These two uses can both be thought of as two browsing experiences, browsing through a list of books and browsing through a list of search results. The search results returned _should_ have enough information to create a nice browsing experience, as each result does include links to each appropriate manifest. Some UI work would be required to take the search results and produce a nice list of manifest to browse.

## Questions

  * How do we let a search UI discover initial or top level facets? Should this information be included in the _'info.json'_ data or perhaps have some special request that will return this information? In the sample code, a request is made with no search query and a facet request of `facet_author`, one of the facet dimensions, but no path. This will do a faceted search and narrow down on `author` but since there is no path to narrow down on, it will essentially return all facets. It more or less works, but is pretty ugly.
  * How do we want to index these facets? Do we want the facets only to be indexed down to the manifest level? This would work well for browsing, since each facet count would represent only the number of books in a category. I am not sure how this would work out in actual search.
  * Should we always return facets? In other words, should all searches be able to take advantage of facets? A UI can disallow the use of facets, but should facets always be an option in the API? This would change some internals in the Lucene search service.
  * Do we want a "drill sideways" functionality, which would allow the user to select multiple values from a category?
 
## TODO

 * search() method should be able to accept NULL Query, translating to a search across all documents
 * Serialization : model objects must have appropriate serializers written to be transmitted to clients
 * (perhaps) different faceting implementation to support nested facets. This would require maintaining a separate facet index.
  
## Resources
 * [Lucene Facets Userguide (v4.1.0)](http://lucene.apache.org/core/4_1_0/facet/org/apache/lucene/facet/doc-files/userguide.html#concurrent_indexing_search) - This was the latest userguide I could find.
 * [Sample Code](https://lucene.apache.org/core/5_2_1/demo/src-html/org/apache/lucene/demo/facet/) - From Lucene project
 
 
 