Command line tool for handling data in the archive.

Group: rosa  
Artifact: rosa-archive-tool  
Version: 2.0.0-SNAPSHOT

### Requirements:
  * list content
  * check content
  * verify content (bit check)
  * ability to handle all existing content
  * metadata transforms?
  * update checksums?
  * guess image order and write file?

### Tool
**First pass**

Keeping in line with the first pass of the core APIs, the initial tool will simply read and validate the data already present in the archive. The following operations will be available:

* list
  * list: list all book collections in the archive
  * list &lt;_collectionId_&gt; : list all books in the collection
  * list &lt;_collectionId_&gt; &lt;_bookId_&gt; : list all items in the book
  * **-showErrors** flag, if present, the tool will show any errors encountered while processing the list command
* check
  * check _[options]_: check everything in the archive
  * check _[options]_ &lt;_collectionId_&gt; : check data in a collection
  * check _[options]_ &lt;_collectionId_&gt; &lt;_bookId_&gt; : check data in a book
    * **-checkBits** forces the tool to check bit integrity along with data consistency.