The code is organized into maven modules in the rosa2 repository. The file structure should follow the maven modules structure below.

## Rosa code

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
  * rosa-search-model (GWT compatible)
* rosa-website
  * rosa-website-model (GWT compatible)
  * rosa-website-core (GWT code, shared between implementations)
  * rosa-website-search (GWT code for search, RPC service, search widgets, etc)
  * rosa-website-viewer (GWT code for image viewing, FSI data service, widgets, etc)
  * rosa-websites
    * rose-website (Roman de la Rose website)
    * pizan-website (Christine de Pizan website)
    * mirador-website (old Java container for Mirador)

## Mirador

JHU fork of Mirador: https://github.com/jhu-digital-manuscripts/mirador

Current AOR customization code is under branch _aor/main_
