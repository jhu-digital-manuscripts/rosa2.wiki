The code is organized into maven modules in the rosa2 repository. The file structure should follow the maven modules structure below.

Group id: rosa  
Version: 2.0.0-SNAPSHOT

* [rosa-archive](https://github.com/jhu-digital-manuscripts/rosa2/wiki/Rosa-Archive-Development)
 * rosa-archive-core
 * rosa-archive-model (GWT compatible)
 * rosa-archive-tool
* rosa-iiif
 * rosa-iiif-image-model (GWT compatible)
 * rosa-iiif-presentation-model (GWT compatible)
 * rosa-iiif-image-core
 * rosa-iiif-image-endpoint
 * rosa-iiif-presentation-endpoint
 * rosa-iiif-presentation-core
* rosa-search
 * rosa-search-core
 * rosa-search-model
* rosa-website
 * rosa-mirador-website (London demo instance of Mirador)
 * rosa-website-impl (GWT code)
  * rosa-website-pizan (Pizan site)
  * rosa-website-rose (Roman de la Rose site)
 * rosa-website-model (GWT compatible)
 * rosa-website-core (GWT code, shared between implementations)
 * rosa-website-search (GWT code for search, RPC service, search widgets, etc)
 * rosa-website-viewer (GWT code for image viewing, FSI data service, widgets, etc)

