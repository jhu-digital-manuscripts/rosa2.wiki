# Introduction

A data release contains all archived data from the AoR project with the exception of images. In addition statistics derived from transcriptions and the way they were worked on are included.

# Format
 
The data is arranged in a file system hierarchy distributed as a [BagIt](https://en.wikipedia.org/wiki/BagIt) package. Releases are numbered and named like aor_drX.zip where X is the number of the release.

The toplevel directory contains data concerning the collection as a whole. In particular it contains csv representations of our google spreadsheets. In addition a README file gives a short explanation of the release and contains a changelog and links to the project and explanation. (TODO: When we do the data release move this explanation to the wordpress site.)

The books subdirectory contains a directory for each book in the collection. Each book directory contains metadata about the book, transcriptions, and the list of images in the book. Each file is prefixed by the book identifier which is also the name of the book directory.
(TODO: Explain each file more fully here. Add corpus spreadsheet.)

The stats subdirectory contains statistics derived from our transcriptions as well as the history of our work on the transcriptions. (TODO: Explain more here.)
