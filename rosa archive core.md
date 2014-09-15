API plus implementation for interacting with content.

Group: rosa  
Artifact: rosa-archive-core  
Version: 2.0.0-SNAPSHOT

###Requirements:
  * Build model from file system or stream
  * Serialize to stream
  * List all content
  * Add content
  * Check the "consistency" of content
  * Verify bit level integrity of data
  * Document all 


### Components
**Serializers** must:
  - read(InputStream, [container for errors {currently list of strings}])
  - write(ObjectToWrite, OutputStream)
  - Need a serializer for several of the model classes, though not all:
    * BookCollection
    * Book
    * IllustrationTitles
    * NarrativeSections
    * CharacterNames
    * ChecksumInfo -> SHA1SUM, maybe bnf.MD5SUM
    * BookScenes -> NarrativeTagging
    * IllustrationTagging -> ImageTagging
    * BookImage lists -> images.csv & images.crop.csv
    * BookDescription & BookMetadata -> description_(en|fr).xml
    * CropInfo -> crop.txt
    * Permissions -> bookid.permissions_lang.html
    * Transcription -> transcription xml file

**Store** is able to manipulate the input streams from the archive.
  - listBookCollection
  - loadBookCollection(id)
  - loadBook(collectionId, bookId)
  - updateBook(collectionId, Book)
  - addBook(collectionId, Book)
  - updateBaseData(...)
  - updateDerivedData(...)
  - checkBitIntegrity
  - checkContent

The first iteration will have only listing, loading, and checking implemented.

**Checker**
The checkers will check data consistency of things in the archive. References will be followed to ensure that all files that are referenced exist in the archive. Bit level checking will be done to ensure data integrity. At a minimum, the checkers will have one method, `checkContent(T itemToCheck, ByteStreamGroup allInputStreams, boolean checkBits)`. 

  - check these items only for items, `T`: 
    * BookCollection
    * Book
  - the ByteStreamGroup holds all of the input streams from the archive in order to check if files are readable and to check bit integrity.
  - the boolean checkBits will denote whether or not bit integrity will be checked.