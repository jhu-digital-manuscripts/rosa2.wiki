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

In order to specify a custom location for the archive, use option: `-D archive.path=<archive_path>`

* _list_
  * list: list all book collections in the archive
  * list &lt;_collectionId_&gt; : list all books in the collection
  * list &lt;_collectionId_&gt; &lt;_bookId_&gt; : list all items in the book
    * **-showErrors** flag, if present, the tool will show any errors encountered while processing the list command
* check
  * check _[options]_: check everything in the archive
  * check _[options]_ &lt;_collectionId_&gt; : check data in a collection
  * check _[options]_ &lt;_collectionId_&gt; &lt;_bookId_&gt; : check data in a book
    * **-checkBits** forces the tool to check bit integrity along with data consistency.
* _update_ (update checksum info) If a file in the archive has been touched since the last checksum update, the checksum will be recalculated and updated in the SHA1SUM file. If the SHA1SUM file does not exist, then it will be created and the checksums for all files in the directory will be added. This can also be done using the _sha1sum_ command (in Unix).
  * update _[options]_ : update checksums of the whole archive
  * update _[options]_ &lt;_collectionId_&gt; : update checksums for collection and all books in the collection
  * update _[options]_ &lt;_collectionId_&gt; &lt;_bookId_&gt; : update checksums for the book
    * **-force** flag will force update all checksum values.
* _update-image-list_
  * update-image-list _[options]_ : update image lists for all books in all collections
  * update-image-list _[options]_ &lt;_collectionId_&gt; : update all image lists for the collection
  * update-image-list _[options]_ &lt;_collectionId_&gt; &lt;_bookId_&gt; : update image list for the book
    * **-force** forces the tool to overwrite any existing image lists. This flag must be used if a book already contains an image list, as the tool will not overwrite by default.
* _crop-images_ (opertions will also generate an image list of the cropped images)
  * crop-images _[options]_ : crop images in all books in all collections
  * crop-images _[options]_ &lt;_collectionId_&gt; : crop images for all books in the collection
  * crop-images _[options]_ &lt;_collectionId_&gt; &lt;_bookId_&gt; : crop all images in the book
    * **-force** : force the tool to crop book images, overwriting any existing cropped images. Any existing cropped image lists will be overwritten.
* _file-map_ - generate a file map useful for renaming files to fit the archive naming standards. Note, this is a best guess based on user input, so it may need to be edited by hand after it is generated. NOTE that if any misc images are present, they MUST be edited by hand after generation in order to give them a proper label.
  * file-map &lt;_collectionId_&gt; &lt;_bookId_&gt; : interactively generate a file map for the book
* _validate-xml_ - validate AoR transcription data against a schema
  * validate-xml &lt;_collectionId_&gt;
  * validate-xml &lt;_collectionId_&gt; &lt;_bookId_&gt;
* _rename-images_ - after a file map is generated, images can be renamed according to the mapping.
  * rename-images _[ -R | -I ]_ &lt;_collectionId_&gt; &lt;_bookId_&gt;
    * -R  --reverse : rename items according to the reverse relationship in the file map.
    * -I --change-id : change only the book ID part of the image names to match the book ID of the book.
* _rename-transcriptions_ - AoR transcriptions can be renamed (and the filename attribute changed accordingly) following the file map.
  * rename-transcriptions _[ -R ]_ &lt;_collectionId_&gt; &lt;_bookId_&gt;
    * ~~-R  --reverse : rename items according to the reverse relationship in the file map.~~
* _generate-tei_ - if a book contains transcriptions in .txt files, use this command to transform the transcription data into a single valid TEI XML file. This file will validate against the tei-ms schema found at: http://www.tei-c.org/release/xml/tei/custom/schema/xsd/tei_ms.xsd
* _generate-annotation-map_ &lt;collection_id&gt;- generates the `id_locations.csv` file used when resolving internal references within the a collection


* _check-aor_ - check AoR transcription files that have not been imported into the archive. Useful for checking transcription files that have just been pulled from Github.

Example: 
 * `java -jar tool.jar check-aor /tmp/aor/Domenichi true` - the extra _true_ argument will signal that the provided path is a book. Check all XML files in this directory.
 * `java -jar tool.jar check-aor /tmp/aor` - will check subdirectories and treat them as "books". Each subdirectory will be searched for XML files, which will be checked.

