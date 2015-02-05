You can get the tool by building it with Maven from source. Maven and Git are needed to grab the code and build the tool. The external program [ImageMagick](http://www.imagemagick.org/) needs to be installed in order to successfully build and use the tool.
 1. Grab the code from Github using Git: <br/>`git clone https://github.com/jhu-digital-manuscripts/rosa2.git`
 1. From within the newly created _rosa2_ directory, install the code using Maven. <br/> `mvn install` <br/> Once this command completes successfully, the tool's executable JAR will be located at `rosa-archive/rosa-archive-tool/target/tool.jar

Once you have the JAR, you can start using it to aid in the import process. A list of commands can be found at <https://github.com/jhu-digital-manuscripts/rosa2/wiki/rosa-archive-tool>

 * External images must be copied to the CIS.
   * rosecollection, biblehistoriale - roheryn.mse.jhu.edu:/sam4/
   * aorcollection, pizancollection - roheryn.mse.jhu.edu:/sam2/
 * Image names must be adjusted to fit the [archive naming scheme](https://github.com/jhu-digital-manuscripts/rosa2/wiki/Rose-File-Naming). Create a file map that maps the original file names to the new file names that fit the naming scheme. This can be done if it is assumed that the original images are in order, with the front cover + pastedown appearing first, followed by possible front matter pages, then the main content pages, possible end matter pages, back pastedown + cover, and possible miscellaneous images at the end. Given the presence of the covers and pastedowns, the number of pages in each of these categories, a file map can easily be generated. The files can then be automatically renamed following this map.  <br/>```<tool> file-map <collection> <book> ``` <br/>
```<tool> rename-images <collection> <book>```
 * Generate the image list. Using the rosa tool, _tool_ update-image-list _&lt;collection&gt; &lt;book&gt;_ an image list will automatically be generated from the images present in the archive in collection and book specified. Note that this command requires [ImageMagick](http://www.imagemagick.org/) on the system on which the command is being executed.
 * If cropping information is available for the images, the images can now be cropped using the rosa tool. _tool_ crop-images _&lt;collection&gt; &lt;book&gt;_ will handle this. Again, imagemagick is required for this command to work.
 * At this point it is a good idea to record the checksum values for all of the images. The rosa tool will handle this and generate a SHA1SUM file in the book directory. _tool_ update _&lt;collection&gt; &lt;book&gt;_ will smartly update any existing SHA1SUM file with new data. The '-force' flag can be used to ignore any current SHA1SUM data and generate a completely new one.
 * Now that the images are in place with the correct names, they can be indexed by the image server. Once the process is complete, they will be accessible on the web through the image server.
 * In order to complete the import process and end up with a valid book in the archive, at a minimum, several more files will need to be copied/created. The description/metadata files and permission files must be present in the archive, one for each language supported by the collection. These files must be added to the checksum file.
 
With the images indexed and all required files in place, the book is now valid and ready to be used by other tools and viewers. Other files can be added to the book, including transcriptions and annotations. They must follow the naming scheme and must pass the rosa tool validator.
