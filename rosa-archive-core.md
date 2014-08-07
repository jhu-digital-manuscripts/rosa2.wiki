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
  - read(InputStream)
  - write(ObjectToWrite, OutputStream)
  - Need a serializer for several of the model classes, though not all:
    * BookCollection (how to handle missing.txt? leave it to the Book serializer)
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
What to do about the transcriptions files? permissions files?

**Store** (should it take a collection id as a constructor argument? or have only static methods)
  - listBookCollection
  - loadBookCollection(id)
  - loadBook(collectionId, bookId)
  - updateBook(collectionId, Book)
  - addBook(collectionId, Book)
  - updateBaseData(...)
  - updateDerivedData(...)
  - checkBitIntegrity
  - checkContent

**Checker**
  - checkBitIntegrity
  - checkContent
  - check these items only for: 
    * BookCollection
    * Book