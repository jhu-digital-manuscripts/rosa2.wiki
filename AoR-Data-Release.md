**In progress text for data release, not an actual data release announcement.**

***


# Introduction

A data release contains all archived data from the AoR project with the exception of images.
In addition statistics derived from transcriptions and the way they were worked on are included.

The data is arranged in a file system hierarchy distributed as a [BagIt](https://en.wikipedia.org/wiki/BagIt) package.
Releases are numbered and named like aor_drX.zip where X is the number of the release.

# Data format
 
The toplevel directory contains data concerning the collection as a whole. A README file gives a short explanation of the
release and contains a changelog. Spreadsheets are included in CSV format.

## Spreadsheets
### books.csv

The books spreadsheets lists books that are mentioned in annotations. The first column is used as the standard title of the book.
The other colummns contain title variants and bibliographic information.

### corpus.csv

The corpus spreadsheet contains metadata about the books which are part of the project. In particular the identifier column gives
the identifier of the book in the archive.

### locations.csv

The locations spreadsheets lists locations that are mentioned in annotations. The first column is used as the standard location name.

### people.csv

The people spreadsheet lists people that are mentioned in annotations. The first column is used as the standard person name.

## Books

The books subdirectory contains a directory for each book in the collection. Each book directory contains metadata about the book, transcriptions,
and the list of images in the book. Each file is prefixed by the book identifier which is also the name of the book directory. For example the directory
`PrincetonK6233` refers Princeton's Paratitla and contains files like `PrincetonK6233.description.xml`.

### BOOK_ID.description.xml

The book description file contains metadata about the book in a custom XML format. A schema is in progress, but not yet available.

### BOOK_ID.images.csv

The images spreadsheet contains an ordered list of page images. The first column is the image identifier, the second is the image width, and the third is the image height. The page images are in reading order.

### BOOK_ID.aor.IMAGE.xml

The `IMAGE` portion of the name is the image identifier from the images spreadsheet without the initial prefix of the book identifier and file extension.
These files contain detailed information about annotations on the corresponding page in a custom XML format. See (TODO: Link to transcribers manual?) for more information.

## Statistics (TODO: Should we include stats?)

The `stats` sub-directory contains statistics derived from our transcriptions as well as the history of our work on the transcriptions.

See https://github.com/jhu-digital-manuscripts/rosa2/wiki/AoR-Statistics for more information.

# Download

* (TODO: Links to download bag.)