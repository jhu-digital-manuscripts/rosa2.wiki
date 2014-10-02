##Definitions
* **MS_ID** Short name of manuscript. For example, the MS_ID for the Cox Macro MS is "CoxMacro".
* **PAGE_NUMBER** is a number padded to the left with zeroes such that it is always three characters long.
* **FLYLEAF_NUMBER** is a number padded to the left with zeroes such that it is always two characters long.
* **IMAGE_EXTENSION** is an image extension such as "tif" or "tiff".
* **BINDING_LABEL** a one or two word description. Some examples are "backcover", "frontcover", "titlelabel", and "spine".
* **MATTER_LABEL** a one or two word description. Some examples are "pastedown" and "bookplateinsert".
* **MISC_LABEL** a one or two word description. Some examples are "colortestbackcover", and "frontanglecover.01".

##Image Names
* *Folios*
  * MS_ID . FOLIO_NUMBER r|v . IMAGE_EXTENSION
* *Binding*
  * MS_ID . binding . BINDING_LABEL . IMAGE_EXTENSION
* *Frontmatter*
  * MS_ID . frontmatter . flyleaf . FLYLEAF_NUMBER r|v . IMAGE_EXTENSION
  * MS_ID . frontmatter . MATTER_LABEL . IMAGE_EXTENSION
* *Endmatter*
  * MS_ID . endmatter . flyleaf . FLYLEAF_NUMBER r|v . IMAGE_EXTENSION
  * MS_ID . endmatter . MATTER_LABEL . IMAGE_EXTENSION
* *Miscellaneous*
  * MS_ID . misc . MISC_LABEL . IMAGE_EXTENSION