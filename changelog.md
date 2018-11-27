Notes for various meetings.

## 10 Oct 2018

* Update DTD used by our tools. This is most noticeable in transcriptions with certain special characters, which had previously been converted to unicode _(similar to: U+00xx)_
* Internal references that have been broken out for an annotation into a separate section are now separate by a comma and whitespace _(", ")_
* To avoid confusion, internal references with multiple targets are no longer turned into links within the annotation transcription. Previously, a user would click to open such internal references without being informed which target would be used. All targets will still appear in the separate _Internal Reference_ section at the bottom of relevant annotations. Given time limitations, we will not be able to present these multi-target references to the user within the transcription in a nice way.
* Allow custom labels to be specified per image. These labels will be added to our `*.images.csv` spreadsheets. The spreadsheets have already been shared for editing.
* Various links related to books referenced in the corpus have been added to the `books.xlsx` spreadsheet. These links should now be available in the viewer similar to the way ISNI links are available for people referenced in annotations. When a book reference is clicked, a menu will appear that allows a user to search for that book within the current book and within the collection. If the referenced book has any related links, they will also appear in this menu.

Work has begun on implementing persistent URLs. These URLs have changed somewhat from our original idea of including data in the viewer's URL path. Instead, the data will be in the URL's fragment. This change has been made due to technical restraints.

--------

## 28 Nov 2018

#### Changes

* Further refined handling of history. It is still not perfect, but is mostly in place and should not crash the viewer if it trips up
* Add new button to open up a "Research Finding" - display a list of events that were recorded as the user moved through the viewer
  * User can add a description or edit the label for each event
  * User can add a description for the entire list of events
  * User can export this list to HTML
    * Exported list has clickable links that will boot up an instance of the viewer

#### Known Issues

* Removing a row from the research finding may result in unexpected behavior
  * Any additional steps added after removal will have incorrect numbering
  * Early tests showed additional steps were unable to be edited, although I have been unable to recreate this bug
* Browser navigation using the Back / Forward browser buttons does not handle multiple panels right now. A user is able to navigate the viewer normally as before, opening up arbitrary panels as they want. However, going back in the browser history will not behave as a user may expect. Panels will not be added or removed as expected. This should not completely break the viewer, but it will behave strangely

#### Next Steps

* RMap still needs to be integrated as an export option. The interactions between the viewer and RMap are largely known, however, much work remains until we can establish a connection between the viewer and RMap.
* The "research finding" UI and HTML export has bugs that need to be fixed. Also needs some testing.
* The handling of panels should be fixed in the browser history.