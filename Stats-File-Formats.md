## Generated Spreadsheets

The spreadsheets are just tables written in CSV (comma separated value) format which can be read by any spreadsheet program. They are also simple enough to just look at in a text editor. Each row has values separated by commas and a row ends in a newline.

***

### book_totals.csv

| book | marginalia | marginalia_words | underlines | underline_words | marks | mark_words | symbols | symbol_words | drawings | numerals | books | people | locations | | TOTAL | TOTAL_WORDS | words/anno | words/marg | words/underline |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

The books table has columns with the specified headers in the following order:

* **book** - Identifier for the book (directory name)
* **marginalia** - Number of marginalia
* **marginalia_words** - Number of words written in marginalia
* **underlines** - Number of underlines. Includes underlines in printed text and marginalia.
* **underline_words** - Number of words underlined. Includes both underlines in printed text and underlined words in marginalia.
* **marks** - Number of marks
* **mark_words** - Number of words marked. Not all marks can be associated with words.
* **symbols** - Number of symbols
* **symbol_words** - Number of symbol words. Not all symbols can be associated with words.
* **drawings** - Number of drawings
* **numerals** - Number of numerals
* **books** - Number of books mentioned in marginalia
* **people** - Number of people mentioned in marginalia
* **locations** - Number of locations mentioned in marginalia
* **TOTAL** - total number of annotations. 
* **TOTAL_WORDS** - total number of words associated with annotations. Simple sum of word counts for each annotation type.
* **words/anno** - mean words per annotation across all annotation types
* **words/marg** - mean words per marginalia
* **words/underline** - mean works per underline

When counting words, each sequence of characters separated by white space is considered a word.

***

### &lt;book_title&gt;.csv

The name of the file is the directory name holding the book. The following spreadsheets are included:

```
* Buchanan_AneDetectioun.csv
* Buchanan_MariaScotorumRegina.csv
* Castiglione.csv
* Castiglione_Newberry.csv
* Domenichi.csv
* Freigius.csv
* Frontinus.csv
* Livy.csv
* Machiavelli.csv
* Melancthon.csv
* Olaus.csv
* Smith.csv
```

| page | id | marginalia | marginalia_words | underlines | underline_words | marks | mark_words | symbols | symbol_words | drawings | numerals | books | people | locations |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

For descriptions of most of the headers, see [book_totals.csv](https://github.com/jhu-digital-manuscripts/rosa2/wiki/Stats-File-Formats#book_totalscsv).

* **page** - non-standard page name. Follows file names of page image/transcription.
* **id** - page number in the book. This can sometimes be the same as _page_.

***

### Vocabulary spreadsheets
This mode of the tool will also generate several vocabulary spreadsheets: one CSV file for each language in each annotation type. All files follow the same naming convention

```
    vocab_<annotation_type>_<language_code>.csv

Files:
 * vocab_marginalia_EL.csv
 * vocab_marginalia_EN.csv
 * vocab_marginalia_ES.csv
 * vocab_marginalia_FR.csv
 * vocab_marginalia_IT.csv
 * vocab_marginalia_LA.csv
 * vocab_marks_EL.csv
 * vocab_marks_EN.csv
 * vocab_marks_IT.csv
 * vocab_marks_LA.csv
 * vocab_symbols_EL.csv
 * vocab_symbols_EN.csv
 * vocab_symbols_IT.csv
 * vocab_symbols_LA.csv
 * vocab_underlines_EL.csv
 * vocab_underlines_EN.csv
 * vocab_underlines_IT.csv
 * vocab_underlines_LA.csv
```

Annotation type can be: marginalia, underline, mark, or symbol. Language code is a two letter designation representing languages. See [ISO-639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) for a table containing these language codes.

All spreadsheets contain a list of words, each associated with the number of times that word was used in the AoR corpus.

| word | count |
|-----|-----|
| | |
| | |
