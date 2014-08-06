The code is organized into maven modules in the rosa2 repository. The file structure should follow the maven modules structure below.

Group id: rosa  
Version: 2.0.0-SNAPSHOT

* [rosa-archive](https://github.com/jhu-digital-manuscripts/rosa2/wiki/Rosa-Archive-Development)
 * rosa-archive-core
 * rosa-archive-model (GWT compatible)
 * rosa-archive-tool
* rosa-iiif
 * rosa-iiif-image-model (GWT compatible)
 * rosa-iiif-present-model (GWT compatible)
 * rosa-iiif-core (separate for image/present?)
 * rosa-iiif-image-endpoint
 * rosa-iiif-present-endpoint
 * rosa-iiif-present-viewer
* rosa-website
 * rosa-website-app
 * rosa-website-model (GWT compatible)
 * rosa-website-core
 * rosa-website-tool

