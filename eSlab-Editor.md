The eSlab document creator/editor is a web application hosted on GitHub that eases the creation of in-game documents. After struggling with formatting issues creating documents manually through SCICompanion I felt it would be easier to invest some time writing a program that gives real-time feedback on the string formatting. Besides, it's always fun to program in something besides SierraScript for a change.

The editor is available <a href="https://doomlazer.github.io/SQ3-TUCR-EPP/">here</a>.

<img src="https://github.com/Doomlazer/SQ3-TUCR-EPP/blob/main/pics/eSlabEditor.png"  width="600" alt="An out-of-date pic showing The eSlab Editor interface, but without the Import/Export text and Insert page buttons that were later added."><br>

The editor allows for setting the document title, author and description in addition to displaying the page's text formatting (Each page is one contiguous string, as seen in the bottom portion of the image above). Formatting is achieved by adding '\t' and '\n' within the string to add indentations and newlines, just how it's done through SCICompanion.

Use the 'Next Page' and 'Previous Page' buttons to navigate and create new pages, but keep and eye on the page count so that you aren't creating blank pages with no content. 

SCI0 text.xxx patch files can be imported from the users computer and new or edited documents can be exported as SCI0 compatible patch files. Be sure to export as a patch file if you want to continue working on a document in the future as changes aren't saved when the window is closed. 

Update: Buttons for Import Text, Export Text and Insert Page have been added. Import Text requires plain text files with the following header info to work properly: 

`Document Title: [Your doc title]`<br>
`Document Author: [Your doc author]`<br>
`Document Description: [Your doc description]`

Export Text automatically added this header.

There are currently some minor issues. The editor doesn't display all font.888 characters correctly because the tff used by the web editor is not yet a 1:1 recreation of the font used in game. However, the characters can still be inserted into the text with the correct hex value and they will display correctly in game (e.g. the Trademark char in the above image appears as a box in the editor, but displays correctly in-game).

Also, while the word wrap formatting is accurate, the text is rendered slightly differently in-game by ScummVM. Also, the title and page positioning is not 100% accurate. The Import Text process also still has some quirks; exporting, then importing may not produce 100% accurate formatting results and you might need to clean up a few pages.

### Testing books in game

The easiest way to test an exported patch file is by doing the following: 

* Create a document using the editor and export the patch as text.302.
* Copy the file into the patch folder replacing the existing text.302 file.
* Start the game and type <b>PUMP SHARK</b> to enable debugging.
* Press <b>CTRL-Y</b> to activate the 'Give Item' command.
* Type <b>21</b> as the item number.
* Type <b>EGO</b> for the item owner. This gives Roger the eSlab Inv. item.
* Type <b>USE READER</b> to use the eSlab.

Text.302 is the default document that comes with the device, so replacing it is an easy way to view a document from the first room of the game. The final version should be renamed to a number under 400 not already used in the <a href="https://github.com/Doomlazer/SQ3-TUCR-EPP/wiki/eSlab-Document-Reader#list-of-books-available-in-game">list of in-game books</a>.