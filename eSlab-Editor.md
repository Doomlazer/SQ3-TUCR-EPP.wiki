The eSlab document creator/editor is a web application hosted on GitHub that eases the creation of in-game documents. After struggling with formatting issues creating documents manually through SCICompanion I felt it would be easier to invest some time writing a program that gives real-time feedback on the string formatting. Besides, it's always fun to program in something besides SierraScript for a change.

The editor is available <a href="https://doomlazer.github.io/SQ3-TUCR-EPP/">here</a>.

<img src="https://github.com/Doomlazer/SQ3-TUCR-EPP/blob/main/pics/eSlabEditor.png"  width="600" alt="The eSlab Editor interface.">

The editor allows for setting the document title, author and description in addition to displaying the page's text formatting (Each page is one contiguous string, as seen in the bottom portion of the image above). Formatting is achieved by adding '\t' and '\n' within the string to add indentations and newlines, just how it's done through SCICompanion.

Use the 'Next Page' and 'Previous Page' buttons to navigate and create new pages, but keep and eye on the page count so that you aren't creating blank pages with no content. 

SCI0 text.xxx patch files can be imported from the users computer and new or edited documents can be exported as SCI0 compatible patch files. Be sure to export as a patch file if you want to continue working on a document in the future as changes aren't saved when the window is closed. 

There are currently some minor issues. The editor doesn't display all font.888 characters correctly because it's .tff is not yet a 1:1 recreation of the font used in game. However, the characters can still be inserted into the text with the correct hex value and they will display correctly in game (e.g. the Trademark char in the above image appears as a box in the editor, but displays correctly in-game).

Also, while the word wrap formatting is accurate, the text is rendered slightly differently in-game by ScummVM. Also, the title and page positioning is not 100% accurate - be sure to test exported patches in-game for issues.

The easiest way to test an exported patch file is by doing the following: 

* Create a document using the editor and export the patch as text.302.
* Copy the file into the patch folder replacing the existing text.302 file.
* Start the game and type 'PUMP SHARK' to enable debugging.
* Press CTRL-Y to activate the give item cheat.
* Type item number 21 for the eSlab.
* Type 'EGO' for the item owner. This gives Roger the eSlab Inv. item.
* Type 'USE READER' to use the eSlab.

Text.302 is the default document that comes with the device, so replacing it is an easy way to view a document from the first room of the game.