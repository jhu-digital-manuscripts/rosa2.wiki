##From the AoR proposal:

**Extend data model from RRDL and DLMM, improve JHU SC prototype to create and manipulate annotations, leverage DC software for preservation**
* Ability to add data to AoR site/archive
* Search tools - search through printed text and annotations in original language and English
  - Updated to use the latest version of Apache Lucene
* For those annotations that reference a passage from another text, present the relevant passage (or full text) to the user
* A viewer for presenting AoR data - present users with digital surrogates of each book, translations, transcriptions, etc
* The viewer will allow users to compare multiple texts simultaneously and independently

______

* Consolidate rare book and manuscript services into a single service for Shared Canvas.
  - Roman de la Rose digital library
  - Chrisine de Pizan digital library
  - Kaiserchronik historical manuscripts
  - Guillaume de Machaut manuscripts from BNF???
  - Must have good documentation :)
* Improve JHU SC viewer
  - Development of SC image viewing capabilities
  - Conceptualization and implementation of annotation capabilities and functionalities envisioned for the study of early modern annotated books
* Tools for managing the archive including adding new data
* Update FSI server to latest version
* Ensure support for latest versions of IIIF image and presentation APIs

----

###September 1, 2014: start

###January 26, 2015: workshop in London
- Completed 7 volumes, full transcription and translation

###By February 28, 2015 end of first 6 months
  - Update and refactor existing RRDL and DLMM code base to accommodate a diverse range of annotated book content and new use case functionalities
    + Archive, workflow, website, API components
	+ Current data model must be extended to handle specific use cases presented by AoR project and other projects planning to use Shared Canvas and IIIF, while maintaining current functionality
	
###After February 28, 2015
  - Collaborate with SC community to decide how to handle common annotation types such as transcriptions and translations in order to facilitate links between different books or different annotations
 

##Other concerns
- What is happening with the Systematic Assertion Model (SAM)? Sounds like it could be useful for annotation creation and editing.
- What will be the involvement between JHU and the other grant recipients, University College London (UCL)? Are they the ones responsible for the Humanities deliverables (12 manuscripts as Shared Canvas)

-----

## Roman de la Rose Digital Library
Website functionality
* Browse manuscripts by category: Repository, common name, currently location, date, origin, type, number of illustrations, number of folios in the manuscript, and the presence of transcriptions
* Search through RRDL archive by keyword or category
* Advanced searches by composing keywords restricted by category using boolean operators
* Display various information as spreadsheet (available manuscripts, narrative sections, etc)
* View openings of a manuscript
* View high resolution images of a single page of a manuscript
* Choose between either flash based or JavaScript based image viewer
* Change the text on the website between English and French
* Display the following project information:
  - Terms and Conditions
  - Partners
  - Project History
  - Donation
  - Blog
  - Contact Us