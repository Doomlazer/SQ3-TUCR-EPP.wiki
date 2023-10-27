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

### Virtual Pet Owners Manual  

**File Name:** text.301<br>
**Title:** Virtual Pet Owners Manual<br>
**In-game author:** Gippazoid Novelty Company<br>
**Real-world author:** DL<br>
**Description:** Owner manual<br>
**Acquired from:** purchasing Virtual Pet<br>
**Price:** Free with purchase<br>

### Welcome to your new eSlab reader  

**File Name:** text.302<br>
**Title:** Welcome to your new eSlab reader<br>
**In-game author:** By eSlab Corp.<br>
**Real-world author:** DL<br>
**Description:** Owner manual<br>
**Acquired from:** purchasing eSlab<br>
**Price:** Free<br>

### Quirk on Quirk: An Autobiography  

**File Name:** text.303<br>
**Title:** Quirk on Quirk: An Autobiography<br>
**In-game author:** Quirk, Son of Keldork<br>
**Real-world author:** DL<br>
**Description:** Quirk recalls the intimate details of his life so far.<br>
**Acquired from:** Quirk<br>
**Price:** TBD<br>

### Guide to Xenon: A Cosmic Gem in the Galactic Hub  

**File Name:** text.304<br>
**Title:** Guide to Xenon: A Cosmic Gem in the Galactic Hub<br>
**In-game author:** Sandy Loam<br>
**Real-world author:** ChatGPT<br>
**Description:** Travel Guide<br>
**Acquired from:** eSlab store<br>
**Price:** TBD<br>

### The Phleebhut Times

**File Name:** text.305<br>
**Title:** The Phleebhut Times<br>
**In-game author:** The Phleebhut Times, LLC.<br>
**Real-world author:** ChatGPT (edited)<br>
**Description:** Phleebhut's most popular, and only, newspaper - century edition<br>
**Acquired from:** eSlab store<br>
**Price:** TBD<br>

### 101 Binary Jokes

**File Name:** text.306<br>
**Title:** 101 Binary Jokes<br>
**In-game author:** Watta F. N. Gipp<br>
**Real-world author:** ChatGPT (edited)<br>
**Description:** A joke book produced by the Gippazoid Novelty Company<br>
**Acquired from:** eSlab store<br>
**Price:** TBD<br>

### MBDecoder Ring Instruction Manual

**File Name:** text.307<br>
**Title:** MBDecoder Ring Instruction Manual<br>
**In-game author:** Watta F. N. Gipp<br>
**Real-world author:** ChatGPT (edited)<br>
**Description:** Monolith Burger Decoder Ring Instruction Manual<br>
**Acquired from:** Auto syncs with eSlab when finding decoder ring<br>
**Price:** Free with purchase<br>

### Cryptography for Janitors

**File Name:** text.308<br>
**Title:** Cryptography for Janitors<br>
**In-game author:** Unknown Author/PhobosPhreak<br>
**Real-world author:** DL<br>
**Description:** Cryptography reference.<br>
**Acquired from:** eSlab store<br>
**Price:** TBD<br>

### The Enigmatic Masquerade

**File Name:** text.309<br>
**Title:** The Enigmatic Masquerade<br>
**In-game author:** Eleanor Mystere<br>
**Real-world author:** ChatGPT<br>
**Description:** A Laura Bow Mystery <br>
**Acquired from:** eSlab store<br>
**Price:** TBD<br>

### Old Adam and the Sea

**File Name:** text.310<br>
**Title:** Old Adam and the Sea<br>
**In-game author:** Ernest Hawingway<br>
**Real-world author:** ChatGPT<br>
**Description:** An Environmental Adventure<br>
**Acquired from:** eSlab store<br>
**Price:** TBD<br>

### Hackers (1995) Movie Script

**File Name:** text.311<br>
**Title:** Hackers (1995) Movie Script<br>
**In-game author:** Rafael Moreu<br>
**Real-world author:** Rafael Moreu<br>
**Description:** The Hackers (1995) movie script.<br>
**Acquired from:** eSlab store<br>
**Price:** TBD<br>

### Rosella's Quest 2: Yet Another Unicorn

**File Name:** text.312<br>
**Title:** Rosella's Quest 2: Yet Another Unicorn<br>
**In-game author:** Berta Milliams<br>
**Real-world author:** ChatGPT<br>
**Description:** Another wacky adventure of Daventry's favorite princess.<br>
**Acquired from:** NeSlab store<br>
**Price:** TBD<br>