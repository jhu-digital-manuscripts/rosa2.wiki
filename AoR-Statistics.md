# AoR Statistics tool

Given a set of directories containing AoR XML transcription files, the tool reports statistics about the transcriptions. Each directory is assumed to correspond to a book, each xml file in a book directory is assumed to correspond to a page, and the ordering of the xml files sorted alphabetically by name is assumed to match the page order of the book.

# Generated spreadsheets

The spreadsheets are just tables written in CSV (comma separated value) format which can be read by any spreadsheet program. They are also simple enough to just look at in a text editor. Each row has values separated by commas and a row ends in a newline.

## books.csv

The books table has columns with the specified headers in the following order:

* **book** Identifier for the book (directory name)
* **marginalia** Number of marginalia
* **marginalia_words** Number of words in marginalia.
* **underlines** Number of underlines
* **underline_words** Number of words underlined
* **marks** Number of marks
* **mark_words** Number of words marked
* **symbols** Number of symbols
* **symbol_words** Number of symbol words
* **drawings** Number of drawings
* **numerals** Number of numerals
* **books** Number of books mentioned in marginalia
* **people** Number of people mentioned in marginalia
* **locations** Number of locations mentioned in marginalia

When counting words, each sequence of characters separated by white space is considered a word.
## BOOK.csv

The name of the file is the directory name holding the book.
The table is the same as books.csv except the first column is the page.
