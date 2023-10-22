The eSlab is a new inventory item that allows Roger to read various manuals, books and other materials. Each book is stored in a separate text.xxx patch file and allows for potentially hundreds of pages in each document. 

**The eSlab can currently only be acquired through debug commands! This will change as soon as the eBookstore is added to the space mall.**

Documents are wirelessly synced in-game at various locations or purchased at a bookstore (coming soon). The eSlab can hold a maximum of 12 documents at a time, but documents can be delete to free up space. 

The last page read of each document is stored so that Roger can easily switch between documents without losing his place. The device is available to be used on most screens while roger is not actively running some other script or action.

## eSlab Book Format

A web-based <a href="https://github.com/Doomlazer/SQ3-TUCR-EPP/wiki/eSlab-Editor">eSlab editor</a> was made to facilitate the creation of new documents, but the underlying structure uses individual text patch files and can be created either in the editor or directly within SCICompanion SCI0 text resources if desired.

The format is as follows:

Line 0: The title of the document.

Line 1: The document author.

Line 2: A brief description of the document.

Line 3: The first page of document. Each page is a separate string. The page is formatted into paragraphs using newline '\n' and tab '\t' commands within the string.

....

Final line: The end of document is signified by adding the text 'ENDOFDOC' without quotes after the final line of the patch file.


## List of books available in-game

This list will continue to expand over time. This section contains SPOILERS!

### text.301  

**Title:** Virtual Pet Owners Manual<br>
**In-game author:** Gippazoid Novelty Company<br>
**Real-world author:** DL<br>
**Description:** Owner manual<br>
**Acquired from:** purchasing Virtual Pet<br>
**Price:** Free with purchase<br>

### text.302  

**Title:** Welcome to your new eSlab reader<br>
**In-game author:** By eSlab Corp.<br>
**Real-world author:** DL<br>
**Description:** Owner manual<br>
**Acquired from:** purchasing eSlab<br>
**Price:** Free<br>

### text.303  

**Title:** Quirk on Quirk: An Autobiography<br>
**In-game author:** Quirk, Son of Keldork<br>
**Real-world author:** DL<br>
**Description:** Quirk recalls the intimate details of his life so far.<br>
**Acquired from:** Quirk<br>
**Price:** TBD<br>

### text.304  

**Title:** Guide to Xenon: A Cosmic Gem in the Galactic Hub<br>
**In-game author:** Sandy Loam<br>
**Real-world author:** ChatGPT<br>
**Description:** Travel Guide<br>
**Acquired from:** Not yet obtainable<br>
**Price:** TBD<br>

### text.305

**Title:** The Phleebhut Times<br>
**In-game author:** The Phleebhut Times, LLC.<br>
**Real-world author:** ChatGPT (edited)<br>
**Description:** Phleebhut's most popular, and only, newspaper - century edition<br>
**Acquired from:** Not yet obtainable<br>
**Price:** TBD<br>

### text.306

**Title:** 101 Binary Jokes<br>
**In-game author:** Watta F. N. Gipp<br>
**Real-world author:** ChatGPT (edited)<br>
**Description:** A joke book produced by the Gippazoid Novelty Company<br>
**Acquired from:** Not yet obtainable<br>
**Price:** TBD<br>

### text.307

**Title:** MBDecoder Ring Instruction Manual<br>
**In-game author:** Watta F. N. Gipp<br>
**Real-world author:** ChatGPT (edited)<br>
**Description:** Monolith Burger Decoder Ring Instruction Manual<br>
**Acquired from:** Auto syncs with eSlab when finding decoder ring<br>
**Price:** Free with purchase<br>

### text.308

**Title:** Cryptography for Janitors<br>
**In-game author:** Unknown Author/PhobosPhreak<br>
**Real-world author:** DL<br>
**Description:** Cryptography reference.<br>
**Acquired from:** Not yet obtainable<br>
**Price:** TBD<br>

### text.309

**Title:** The Enigmatic Masquerade<br>
**In-game author:** Eleanor Mystere<br>
**Real-world author:** ChatGPT<br>
**Description:** A Laura Bow Mystery <br>
**Acquired from:** Not yet obtainable<br>
**Price:** TBD<br>