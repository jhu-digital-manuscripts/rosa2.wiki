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
* update (update checksum info) If a file in the archive has been touched since the last checksum update, the checksum will be recalculated and updated in the SHA1SUM file. If the SHA1SUM file does not exist, then it will be created and the checksums for all files in the directory will be added. This can also be done using the _sha1sum_ command (in Unix).
  * update _[options]_ : update checksums of the whole archive
  * update _[options]_ &lt;_collectionId_&gt; : update checksums for collection and all books in the collection
  * update _[options]_ &lt;_collectionId_&gt; &lt;_bookId_&gt; : update checksums for the book
    * **-force** flag will force update all checksum values.
* update image lists
  * update-image-list _[options]_ : update image lists for all books in all collections
  * update-image-list _[options]_ &lt;_collectionId_&gt; : update all image lists for the collection
  * update-image-list _[options]_ &lt;_collectionId_&gt; &lt;_bookId_&gt; : update image list for the book
    * **-force** forces the tool to overwrite any existing image lists. This flag must be used if a book already contains an image list, as the tool will not overwrite by default.
* crop-images (opertions will also generate an image list of the cropped images)
  * crop-images _[options]_ : crop images in all books in all collections
  * crop-images _[options]_ &lt;_collectionId_&gt; : crop images for all books in the collection
  * crop-images _[options]_ &lt;_collectionId_&gt; &lt;_bookId_&gt; : crop all images in the book
    * **-force** : force the tool to crop book images, overwriting any existing cropped images. Any existing cropped image lists will be overwritten.
* file-map - generate a file map useful for renaming files to fit the archive naming standards. Note, this is a best guess based on user input, so it may need to be edited by hand after it is generated. NOTE that if any misc images are present, they MUST be edited by hand after generation in order to give them a proper label.
  * file-map &lt;_collectionId_&gt; &lt;_bookId_&gt; : interactively generate a file map for the book
* validate-xml - validate AoR transcription data against a schema
  * validate-xml &lt;_collectionId_&gt;
  * validate-xml &lt;_collectionId_&gt; &lt;_bookId_&gt;
* rename-images - after a file map is generated, images can be renamed according to the mapping.
  * rename-images _[ -R | -I ]_ &lt;_collectionId_&gt; &lt;_bookId_&gt;
    * -R  --reverse : rename items according to the reverse relationship in the file map.
    * -I --change-id : change only the book ID part of the image names to match the book ID of the book.
* rename-transcriptions - AoR transcriptions can be renamed (and the filename attribute changed accordingly) following the file map.
  * rename-transcriptions _[ -R ]_ &lt;_collectionId_&gt; &lt;_bookId_&gt;
    * -R  --reverse : rename items according to the reverse relationship in the file map.