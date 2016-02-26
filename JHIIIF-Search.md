# Rough draft of a IIIF Search specification

## Introduction

JHU needs to be able to search more flexibly than allowed for by http://iiif.io/api/search/0.9/. In particular we need to be able to return canvases within a given manifest or collection which have certain characteristics.

In addition we need support for nested boolean queries and a syntax for the client to construct such queries.

## Integration with IIIF Presentation API

Just as in IIIF Search API resources indicate the JHIIIF Search service is available.

    {
      "service": {
        "@context": "http://manuscriptlib.org/jhiiif/search/context.json",
        "@id": "http://example.org/manifest/name/jhsearch",
        "profile": "http://manuscriptlib.org/jhiiif/search/profile"
      }
    }

## Search model

Each object is indexed as a set of fields. The standard fields must be present as shown below. Depending on the content, implementations will add other fields to suit their needs.
A query returns objects that match unions and intersections of these fields.

### Standard fields

| Field | Type | Cardinality | Description | 
| --- | --- | --- | --- |
| object_id | URI | 1 | URI of matched presentation API object |
| object_type | URI | 1 | Type of matched object |
| collection_id | URI | 0-* | URI of collection containing object |
| manifest_id | URI | 0-1 | URI of manifest containing object |

### AoR fields for canvas objects

| Field | Type | Cardinality | Description | 
| --- | --- | --- | --- |
| marginalia | Text | 0-* | Transcription of marginalia, translation of transcription, referenced text |
| symbol | Id | 0-* | symbol id|
| drawing | Id | 0-* | drawing id|
| numeral | Text | 0-* | number and referenced text|
| mark | Id  and Text| 0-* | mark id and referenced text |
| errata | Text| 0-* | correction and referenced text |
| underline | Text| 0-* | underlined text |

### Syntax

 Grammar:
 * **Query** -> **Term** or `(` **Query** (**Operation** **Query**)+ `)` *must be same operation*
 * **Operation** -> `&` or `|`
 * **Term** -> **Field**`:`**Value**
 * **Field** -> [\w_-]+ (letters, _, -)
 * **Value** -> `'`.*`'` *backslash is escape character*

_Grammar_:

* **Query** - a query can simple or complex. A simple query is a term. A complex query is a boolean operation on two sub-queries and must be surrounded my parenthesis.
    * Term
    * `(QUERY OPERATION QUERY)`
* **Operation** - Mechanism to combine two queries.
    * `&` - Intersection operation - Match objects which match all sub-queries.
    * `|` - Union operation - Match objects which match any sub-query.
* **Term** - Matches objects which contain a field which matches the value. The exact mechanics of that matching depend on the implementation.
    * `FIELD:VALUE`
* **Field** - a search field recognized by the search service, used to narrow search results. Valid characters include any letter, lower case or upper case, underscore, and hyphen
    * [\w_-]+
* **Value** - a word or phrase to search for. All characters are valid. The Value should be surrounded by single quotes. Any other single quotes (or apostrophe) should be escaped.
    * "" ~.*~ ""

Examples
  * title:'pig cow'
  * title:'"cows are great" + pig'
  * (title:'cow' & manifest_id:'http://example.org/manifest/name/')

#### Lucene implementation notes

Text fields support lucene query syntax: [https://lucene.apache.org/core/5_2_1/queryparser/org/apache/lucene/queryparser/simple/SimpleQueryParser.html]

Note the special behavior of some characters. Those may have to be escaped in the *lucene syntax* depending on what the client wants the behavior to be. 

## Making a query

PRESENTATION_OBJECT_URI/jhsearch?q=(marginalia:earth & symbol:moon)&o=40&m=20

Example: `http://example.org/iiif/FarmAnimals/manifest/jhsearch?q=cow&o=40&m=20`

Parameters:
* **q** : query in syntax above. If it can't be parsed, returns 400 error.
* **o** : (OPTIONAL) offset position of the first match which the search service should return in the list of total results.
* **m** : (OPTIONAL) number of matches which the search service will return per results page.
* **r** : (OPTIONAL) resume token to resume a search.

## Search Result

``` javascript
    {
      "@context": "http://manuscriptlib.org/jhiiif/search/context.json",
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

Unimplemented. Just speculation for now. Make this more abstract.

Service at some place like OBJECT_URI/jhsearch/info.json?

Metadata about available search fields...

``` javascript
// Search Service Info request data format:
// All fields are required, unless marked (OPTIONAL)
{
  query : {
	fields: [ ], // Array of search fields. Strings here will match with keys in 'search.inputs'. No defaults.
	operators: [ ], // (OPTIONAL) Array of search search operators (currently not used). No defaults
	delimiters: {
	  'term' : '&',	// character to delimit search terms. Default: '&'
	  'field' : ':'	// character to delimit a search field and value. Default: ':'
	}
  },
  search : {
	// Drop down element. In an advanced search UI, this element will let a query fragment be restricted to a single field.
	'categories' : {
	  'label' : 'Categories', // Drop down label, human readable. Default: 'Categories'
	  'class' : 'advanced-search-categories', // CSS class. Default: 'advanced-search-categories'
	  'choices' : [ ] // All possible search fields. No defaults.
	},
	// User input config. These will create UI elements for different search fields. Input key MUST  match a name in the 'query.fields] array.
	// If a search field exists but has no associated input here, defaults will be used as described below.
	'inputs' : {
	  // ----- DEFAULTS --------
	  // Any search field with no associated Input config will use these settings.
	  // '{field}' string will be replaced with the search field name, as seen in the query.fields property.
	  '{field}' : {
		'label' : '',	// Human readable label. No default.
		'class' : 'advanced-search-{field}',	// CSS class for input. Default: 'advanced-search-{field}'
		'type' : 'text',	// Type of input (text|dropdown). Default: 'text'
		'query' : '{field}',	// String to use as the field when constructing the search query. Default: '{field}'
		'placeholder' : 'Search {field}' 	// Place holder text to display to the user, used only for 'text' input.
	  }, // ----- END DEFAULT -----
	  
	  // ----- Case of set options, you can use a drop down to limit user input. -----
	  // These MUST be specified in the search.inputs config, as default settings will force a field
	  // to use text input.
	  {
	    'type' : 'dropdown',
		'choices' : [ ], // Array of Strings with all possible user choices. These strings will be displayed to the user and will be HTML escaped.
		'addBlank' : true, 	// (TRUE|FALSE) will add a blank option at the top of the list if TRUE.
	  }
	  
	  // TODO: syntax to specify both dropdown + text input
	}
  }
}
```