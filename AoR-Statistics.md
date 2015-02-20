# AoR Statistics tool

Given a set of directories containing AoR XML transcription files, the tool reports statistics about the transcriptions. Each directory is assumed to correspond to a book, each xml file in a book directory is assumed to correspond to a page, and the ordering of the xml files sorted alphabetically by name is assumed to match the page order of the book.

# Generated spreadsheets

The spreadsheets are just tables written in CSV (comma separated value) format which can be read by any spreadsheet program. They are also simple enough to just look at in a text editor. Each row has values separated by commas and a row ends in a newline.

## books.csv

The books table has columns in the following order:

* book
* marginalia
* marginalia_words
* underlines
* underline_words
* marks
* symbols
* drawings
* numerals
* books
* people
* locations




## BOOK.csv

The table is the same as books.csv except the first column is the page.
