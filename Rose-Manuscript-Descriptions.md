Following are some of the TEI encoding conventions that we are using for the Roman de la Rose manuscript descriptions. These description are TEI based XML documents that contain prose description and manuscript metadata. They follow the naming convension: 

&lt;ID&gt;.description_&ltlanguage_code&gt;.xml

### Conventions common to all sections

* Enclose folio numbers in a &lt;locus&gt; element whenever it is encountered. These will always appear in the QUIRES section but may also appear in other sections.
  * When enclosing a range of folia, use @from and @to for the beginning and ending of the range respectively
* Enclose text that needs italics in &lt;hi rend="italics"&gt;...&lt;/hi&gt;


### &lt;fileDesc&gt; section

Most of the descriptive information about the manuscript as a whole is found here. Information about the intellectual content of the individual texts in a manuscript are encoded in the &lt;msItem&gt; section described below. The following section will always appear directly following &lt;fileDesc&gt;:

```
<titleStmt>
    <title>;Roman de la Rose</title>
</titleStmt>
<publicationStmt>
    <distributor>MSEL</distributor>
</publicationStmt>
```

The &lt;titleStmt&gt; and &lt;publicationStmt&gt; will be followed by up to ten descriptive sections based on the (???) bibliographical conventions. These will be represented by a series of &lt;note&gt; elements all contained by a single &lt;notesStmt&gt; element. Each &lt;note&gt; will have @rend in all caps describing the content of that section. *Please note: we were using @type instead of @rend, but this was changed on 22 August 2008. David will correct all existing descriptions.* Following are the @rend for each of the sections.
* IDENTIFICATION
* COMMON NAME
  * This is not part of the original manuscript description format followed by Tim Stinson. We added this as a way to encode a nickname by which the manuscript is known but that is not its official shelfmark.
* BASIC INFORMATION
* MATERIAL
  * Enclose the type of material (paper or parchment) in &lt;material&gt;...&lt;/material&gt;
* QUIRES
  * The  QUIRES section should contain a &lt;list&gt; element that contains &lt;head&gt;Collation:&lt;/head&gt; followed by a series of &lt;item&gt; elements containing a description of each quire. These &lt;item&gt; elements contain @n for the quire number and usually a &lt;locus&gt; element with @from for the beginning and @to for the ending folio of that quire. The &lt;item&gt; can also contain text that describes the quire.
    * &lt;item n="III"&gt;&lt;locus from="13" to="19"&gt;13-19&lt;/locus&gt;(one leaf missing)&lt;/item&gt;
* LAYOUT
* SCRIPT
* DECORATION
* BINDING
* HISTORY
* TEXT

Each &lt;note&gt; element contains one or more &lt;p&gt; elements that contains the text of a section.

### &lt;sourceDesc&gt; section

This section contains &lt;bibl&gt; and &lt;msDesc&gt; elements that describe different aspects of the manuscript. This data serves as a brief description or citation of the manuscript. Each element contains several subelements.

#### &lt;bibl&gt;

* &lt;note type="format"&gt; should have either manuscript or printed book as a value.
* &lt;note type="commonName"&gt; This is not part of the original manuscript description format followed by Tim Stinson. We added this as a way to encode a nickname by which the manuscript is known but that is not its official shelfmark. We had originally put this in as a "section" as above, but it works better as a &lt;note&gt; within &lt;sourceDesc&gt;
* &lt;title&gt;. This will usually be "Roman de la Rose". [check with Tim Stinson about this]
* &lt;extent&gt; contains subelements &lt;measure&gt; and &lt;dimensions&gt;
  * The subelement &lt;measure&gt; contains text describing the number of pages or folios. The number alone should also be recorded in @quantity and the type of unit (folios or pages) is recorded in @unit
  * The subelement &lt;dimensions&gt; contains two elements: &lt;height&gt; and &lt;width&gt;. Each element contains @unit="mm" and the value of the element is the number of mm's high or wide.
* &lt;note type="illustrations"&gt; contains the number of illustrations in the manuscript, if known
  * leave this element out entirely if you do not have a number
  * enter only whole numbers without words in the value
* &lt;note type="material"&gt; contains the terms "paper" or "parchment" to describe the material on which the manuscript is written
* &lt;pubPlace&gt; contains the country and/or city where the manuscript was produced
* &lt;date&gt; contains the date (or approximate date) that the manuscript was produced
  * for single dates, including single approximate dates, use @value
  * for uncertain dates such as "last half of 16th century" use @notBefore and @notAfter

#### &lt;msDesc&gt; section

* &lt;msIdentifer&gt; contains subelements that describe where the manuscript is currently held
  * &lt;settlement&gt; contains the city that currently houses the manuscript
  * &lt;repository&gt; contains the library, archive, or other entity that houses the manuscript
  * &lt;idno&gt; contains the identification number or shelfmark of the manuscript within the scheme of the repository
* &lt;msContents&gt; contains descriptions of all of the texts in the manuscript. This element is included even if there is only one text present.
  * &lt;msItem n="1"&gt; is the container element for each text. The @n should go in order starting with 1
    * &lt;locus from="1" to="100"&gt;1-100&lt;/locus&gt; contains the range of folia for each separate text.
    * &lt;note type="folios"&gt;100&lt;/note&gt; contains the number of folios for a particular text
    * &lt;title&gt;text title&lt;/title&gt;
    * &lt;note type="textid"&gt;rose&lt;/note&gt; identifier for text
    * &lt;note type="illustrations"&gt;10&lt;/note&gt; contains the number of illustrations for a particular text
      * enter only whole numbers without words in the value
      * do not include this element if the text is not illustrated
    * &lt;note type="linesPerColumn"&gt;38&lt;/note&gt; contains the number of lines per column for each text
    * &lt;note type="columnsPerFolio"&gt;2&lt;/note&gt; contains the number of lines per folio for each text
    * &lt;note type="leavesPerGathering"&gt;8&lt;/note&gt; contains the number of leaves per gathering for each text


### &lt;text&gt; section

In order to validate against the TEI schema, the manuscript description must have a &lt;text&gt; element with a &lt;body&gt; child element. In addition, the &lt;body&gt; element must have a &lt;div&gt; child element. The &lt;div&gt; &lt;/div&gt; should be empty unless we decide to enclose the entire TEI transcription within it.

***

### XML Description To Data Model Mapping
The TEI description files are mapped to the BookMetadata object for metadata (and in the future, the BookDescription object for prose description).

* date: *&lt;date&gt;*
* yearStart: *&lt;date notBefore="yearStart INT"&gt;*
* yearEnd: *&lt;date notAfter="yearEnd INT"&gt;*
* currentLocation: &lt;msDesc&gt;&lt;msIdentifier&gt;&lt;*settlement*&gt;
* repository: &lt;msDesc&gt;&lt;msIdentifier&gt;&lt;*repository*&gt;
* shelfmark: &lt;msDesc&gt;&lt;msIdentifier&gt;&lt;*idno*&gt;
* origin: &lt;bibl&gt;&lt;*pubPlace*&gt;
* dimensions: combines *width* and *height* elements
* width: &lt;bibl&gt;&lt;extent&gt;&lt;dimensions&gt;&lt;*width unit=".."*&gt;
* height: &lt;bibl&gt;&lt;extent&gt;&lt;dimensions&gt;&lt;*height unit=".."*&gt;
* numberOfIllustrations: &lt;bibl&gt;*&lt;note type="illustrations"&gt;*
* numberOfPages: &lt;bibl&gt;&lt;extent&gt;*&lt;measure quantity="numberOfPages INT" unit=".."&gt;*
* type: &lt;bibl&gt;*&lt;note type="format"&gt;*
* commonName: &lt;bibl&gt;*&lt;note type="commonName"&gt;*
* material: &lt;bibl&gt;*&lt;note type="material"&gt;*
* texts: all in element &lt;msDesc&gt;&lt;msContents&gt;&lt;msItem n="INTEGER"&gt;
  * linesPerColumn: *&lt;note type="linesPerColumn"&gt;*
  * columnsPerPage: *&lt;note type="columnsPerFolio"&gt;*
  * leavesPerGathering: *&lt;note type="leaversPerGathering"&gt;*
  * NumberOfIllustrations: *&lt;note type="illustrations"&gt;*
  * numberOfPages: *&lt;note type="folios"&gt;*
  * id: *&lt;note type="textid"&gt;*
  * title: *&lt;title&gt;*
  * firstPage: *&lt;locus from="firstPage INT"&gt;*
  * lastPage: *&lt;locus to="lastPage INT"&gt;*