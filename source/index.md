# BrailleBlaster User Manual

```{contents} Table of contents
:depth: 4
```

## Getting Started

### Modifying the View

BrailleBlaster’s customizable interface allows you to adjust the size
and placement of tools to suit your preferences.

#### Changing Font Size

Font Size can be increased or decreased to your preferred text size. Be
aware that increasing or decreasing the font size may change how much
text is shown on the screen in the Print and Braille Views.

To change Font Size either go to View \> Increase Font Size or Decrease
Font Size. You can also use the shortcuts (Ctrl + “+”) to Increase Font
Size OR (Ctrl + “-”) to Decrease Font Size.

#### Modifying Toolbar Icons

The button icons on the toolbar can be displayed or hidden from view.
The size of the icons can also be changed by going to View \> Icon Size.
This gives you the option of having Small, Medium, or Large icons. How
much text is shown in the Print and Braille Views of your document is
also dependent on Icon Size.

To change how the toolbar buttons are displayed:

1.  Go to View \> Toolbar. The buttons that are currently shown on the
    toolbar have check marks beside them.
2.  Check or uncheck which grouping of buttons you would like to have
    shown or hidden in the toolbar.  
    **Note:** The default for the toolbar buttons is all groupings are
    shown in the toolbar, except for the View and Math tools.

(toggle-views)=
#### Toggle Views

You can choose to hide or display text views on your screen allowing you
to focus on one view or multiple views.

1.  Go to View \> Toggle Views. This shows which views you have open in
    the main window with check marks beside the following views:

    ![View window with Toggle Views highlighted](toggleviews.PNG "View window with Toggle Views highlighted")

    - **Print (Alt + P):** Shows the Print text.

      **Note:** You can only make changes to the text from within the
      Print View.

    - **Braille:** Shows the Braille text.
    - **Style:** Shows which style is applied to the text.
    - **Breadcrumbs:** Shows what styles are applied to sections of the
      text in the bottom section of the toolbar. Like a trail of
      breadcrumbs, it shows every style used leading up to that specific
      piece of text.

2.  Unchecking an item hides the view from the window.

3.  Whenever a view is hidden and then displayed it moves to the right-hand
    side of the screen.

**Note:** At least one view must always be displayed.

#### Rearrange Views

BrailleBlaster allows you to arrange the print, braille, and style views
in the order that works best for you.

To arrange the views:

1.  Go to View \> Toggle Views \> Rearrange Views
2.  From here, you can select Move Up or Move Down to switch where each
    view is displayed on the screen.

![Views are arranged vertically, style, print, braille](rearrangeviews.PNG "Views are arranged vertically, style, print, braille")

**Note:** The views display from left to right starting with the first
item in the list.

#### Changing Simulated Braille to ASCII

By checking or unchecking View Braille in the main View menu, you can
choose whether you want the text in the Braille View and Braille Preview
to appear as simulated braille or ASCII.

![View window with View Braille highlighted](viewbraille.PNG "View window with View Braille highlighted")

**View Braille Checked**  
![Braille view with lots of braille](viewbraillebraille.PNG "Braille view with lots of braille")

**View Braille Unchecked**  
![Braille view with lots of ASCII text](viewbrailleASCII.PNG "Braille view with lots of ASCII text")

(previewing-your-file-as-an-embossed-braille-document)=
#### Previewing Your File as an Embossed Braille Document

The Braille Preview displays how the file appears as an embossed BRF.
The braille pages are displayed in 2 Page View mode. This side-by-side
view is like looking at an open-bound book, with the even numbered
braille pages on the left and the odd numbered braille pages on the
right. This allows you to ensure the content is presented correctly in
interpoint documents, such as when certain things need to be on facing
pages or space needs to be allotted for graphics. When viewing
Single-sided materials, 2 Page View can be turned off in Braille Preview
by going to View \> 2 Page View and unchecking it.

To preview a BRF go to File \> Braille Preview OR use the keyboard
shortcut (Alt + Home). This opens the Braille Preview window.

![Braille Preview window showing braille next to braille](braillepreview.PNG "Braille Preview window showing braille next to braille")  
**Note:** When you open a BRF in BrailleBlaster it appears in this
Braille Preview window. You cannot edit the BRF, but it can be embossed
by going to File \> Emboss within the Braille Preview menu or using the
keyboard shortcut (Ctrl + E).

Within the Braille Preview, you can navigate through the document by:

- Print Page Number: The page number normally displayed in the top-right
  corner of a braille page.

![Braille Preview window with Print Page Number radio button selected](braillepreviewprint.PNG "Braille Preview window with Print Page Number radio button selected")

- Braille Page Number: The page number normally displayed in the
  bottom-right corner of a braille page (including T-Pages and P-Pages).

![Braille Preview window with Braille Page Number radio button selected](braillepreviewbraille.PNG "Braille Preview window with Braille Page Number radio button selected")

- Ordinal Page Number: The page number out of the total number of pages
  in your document, regardless of how the print and braille page numbers
  appear.

![Braille Preview window with Ordinal Page Number radio button selected](braillepreviewordinal.PNG "Braille Preview window with Ordinal Page Number radio button selected")

You can also navigate using the Find textbox if you need to find a
specific section in the text. Narrow down your search further with these
two checkboxes:

- Six Key: This checkbox allows a Six Key Input option for searching the
  text. If unchecked, ASCII should be entered to search.
- Uppercase: The uppercase checkbox only becomes available when a BRF is
  loaded into BrailleBlaster. When checked, it takes lowercase ASCII
  that BrailleBlaster produces in the Find textbox and uses it to find
  uppercase ASCII that is in the document. This is important because
  some BRFs use uppercase ASCII to simulate braille while others use
  lowercase ASCII.

Use the Next and Previous buttons to find specific instances of text you
are looking for. When a search reaches the end of the document, it
restarts at the beginning.

The Braille Preview window also has a status line in the lower left
corner that provides navigation help by displaying the page number
(based on your navigation selection), line number, and cell number the
cursor is currently on. This information is accessible to screen
readers.

### Basic File Operations

BrailleBlaster makes creating, opening, and saving files easy through
the use of keyboard shortcuts.

#### Creating Files

When creating a new document, go to File \> New or use the shortcut
(Ctrl + N) to begin working in a new blank tab/page.
If another document is already open, it stays open in its own tab. See
{ref}`Working with Multiple Documents <working-with-multiple-documents>`.

##### Pasting Text

You can copy text from another document and paste it into
BrailleBlaster, including special symbols not available on the keyboard.
Text pasted from another program automatically formats into the Body
Text style (3-1 margins), with each line as its own paragraph.

Text copied from a BrailleBlaster document keeps its styles when you
paste it into the same document or into another open BrailleBlaster
document. The paragraph you paste into takes the style of the first
paragraph you copied.

Add additional formatting and print page numbers to your
document using {ref}`Styles <formatting-styles>` the {ref}`Page <adding-print-page-numbers>` tool.

##### Creating an Original Document

If you are creating a document from scratch, you can type your text
directly into BrailleBlaster. Formatting and editing can be applied as
you create your document.

(opening-files)=
#### Opening Files ![Open files icon](openicon.PNG "Open files icon")

If you want to open a file in BrailleBlaster or continue working on a
file you have already created, go to File \> Open or use the keyboard
shortcut (Ctrl + O) to open the file. If another document is already
open, the file opens in a new tab. See
{ref}`Working with Multiple Documents <working-with-multiple-documents>`.  
BrailleBlaster opens many different types of files. When you select Open
in the File menu, a list of the recognized file types is displayed.

**Note:** LaTeX is converted into ASCII Math when opened in
BrailleBlaster **except** in NIMAS XML, TXT, BRL, and ZIP file types.

- BB XML (\*.bbx)

- BB Archive (\*.bbz)

- Braille Ready File (\*.brf) **Note:** When BrailleBlaster opens a BRF,
  it opens in the {ref}`Braille Preview <previewing-your-file-as-an-embossed-braille-document>` window and no changes can be made to the
  file.

- Braille text (\*.brl)

- Microsoft Word files (\*.docx)

- EPUB e-books (\*.epub)

- HTML files (\*.htm or \*.html)

- Markdown files (\*.md)

- Open Document files (\*.odt)

- LaTeX files (\*.tex)

- Text files (\*.txt)

- XHTML files (\*.xhtml or \*.xhtm or \*.xht)

- NIMAS XML files (\*.xml)

- NIMAS zipped files (\*.zip)

(opening-word-files)=
##### Opening Microsoft Word Files

When you open a Microsoft Word file (DOCX), BrailleBlaster keeps as much
of its layout as it can:

- **Page breaks:** Manual page breaks, and paragraphs with "Page break
  before" turned on, become braille page breaks, the same as using the
  {ref}`Page Break <adding-braille-page-numbers>` tool.
- **Unnumbered list styles:** Paragraphs in the Word styles List,
  List 2 through List 9, List Continue, and List Paragraph (when Word
  does not number them) become list items with 1-3 margins and no
  bullet. Line breaks inside these paragraphs are kept.
- **Bulleted and numbered lists:** Paragraphs that Word numbers or
  bullets become list items with their bullets or numbers.
- **Indent styles:** A Word paragraph style named after a braille
  indent, such as "1-3" or "3-5", gets the
  {ref}`numeric style <numeric-styles>` with the same name.
- **Emphasis and capitals across paragraphs:** When bold, italic, or
  other emphasis, or a passage in all capitals, continues from one
  List Paragraph paragraph into the next, BrailleBlaster translates it
  as one UEB passage instead of ending and starting the passage again
  at each paragraph.

Other paragraphs become Body Text (3-1 margins). Check the formatting
after opening a Word file and apply styles where needed.

##### Using a NIMAS XML File

Within a NIMAS XML file, some of the print may be automatically
formatted to the correct style for the braille document, such as print
and braille page numbering, designation of headings, identification of
tables, lists, and more. These automatic formats may need to be changed
manually to ensure the print formatting correctly matches the braille
formatting. For example, the headings may appear bold throughout the
print file, but this font attribute is not needed in the braille
transcription. For more information about working with NIMAS files go to
the {ref}`Operations Specific to NIMAS Files section <operations-specific-to-nimas-files>`.

If your file contains MathML, it is converted to ASCII Math and
translated into your chosen math braille code.

If an image in the file has alt text, BrailleBlaster puts the alt text
in a new 7-5 paragraph right after the image, marked with Transcriber
Note Symbols. If the image is inside a paragraph, the note goes after
that paragraph. Review these notes and edit or delete them as needed.

BrailleBlaster also recognizes some extra NIMAS markup that publishers
and transcribers can add to a file:

| Markup | Imported as |
|----|----|
| List item with class `bai-exercise` | Exercise Material style |
| List item with class `bai-index` | Index style |
| List item with class `bai-toc-entry` | TOC style |
| List item with class `bai-toc-center` | TOC Centered Heading |
| `bai-script` | Script emphasis |
| `bai-trans1` to `bai-trans5` | Transcriber-Defined Typeforms 1 to 5 |
| `bai-play` with level 0 or 1 | Prose Play 1-3 or Prose Play 5-3 |
| `bai-verse` with level 0 or 1 | Verse Play 1-5 or Verse Play 3-5 |
| `bai-stage` with level 0 or 1 | Stage Directions 7-7 or Stage Directions 9-7 |

(opening-older-files)=
##### Opening Files from Earlier Versions of BrailleBlaster

BrailleBlaster opens BBX and BBZ files made with BrailleBlaster 1.x and
BrailleBlaster 2.0. Open them the same way as any other file. As the
file opens, BrailleBlaster converts it to the current format and shows a
File converted message that tells you which version of BrailleBlaster
made the file.

Most of the document is converted with its formatting, including
headings and other styles, emphasis, lists, poems, tables, print page
numbers, volumes, images, line numbers, boxes, and page breaks. A part
that cannot be converted exactly is added as Body Text. Its text is kept,
but its formatting is not. The File converted message tells you how many
items were added as Body Text. In files from BrailleBlaster 2.0, these
are added as Body Text:

- table of contents entries
- spatial math
- styles and items the current version does not have
- tables that cannot be read
- math that cannot be converted

BrailleBlaster translates the converted document again with your current
settings. Braille that was stored in the old file is not kept.

Review the formatting before you emboss a converted document. Look for
text that was added as Body Text and apply the correct style to it.

Your original file is not changed. The document's tab shows the name
"*name* (converted).bbz". The first time you save the document,
BrailleBlaster opens the Save As window with that name suggested, so you
keep the original file unless you choose its name.

#### Saving Files ![Save files icon](saveicon.PNG "Save files icon")

There are several unique file types that BrailleBlaster uses when saving
a file.

**BrailleBlaster ZIP File (BBZ):** BBZ is the default BrailleBlaster
file type. It is a zipped NIMAS file set. When the ZIP file is saved, it
saves as a BBZ. This allows images to remain in the file.

**BrailleBlaster XML File (BBX):** XML stands for eXtensible Markup
Language. BBX was the previous file standard for BrailleBlaster. Now
BrailleBlaster saves everything as a BBZ, see above. You can still open
BBX files, including files made with BrailleBlaster 1.x and 2.0. See
{ref}`Opening Files from Earlier Versions of BrailleBlaster <opening-older-files>`.

**Braille Ready File (BRF):** BrailleBlaster allows files to be saved as
a BRF. You can also save your file in the Portable Embosser Format
(PEF). These are the file formats that are used to Emboss the document.

**Note:** You cannot edit a BRF or PEF in BrailleBlaster. Make desired
changes before saving as BRF or PEF. You can download BrailleZephyr (a
free and simple BRF editor) to edit BRFs.

To save a BRF or PEF, go to File \> Export \> Save BRF/PEF. Selecting this option
saves your entire document as a single BRF or PEF. It opens the Save
window and allows you to name your file.

For more information about BRFs within BrailleBlaster, see
{ref}`Previewing Your File as an Embossed Braille Document <previewing-your-file-as-an-embossed-braille-document>`.

(working-with-multiple-documents)=
#### Working with Multiple Documents

You can have more than one document open in BrailleBlaster at the same
time. Each open document has its own tab at the top of the main window,
labeled with the document's file name. A new document that has not been
saved yet is labeled "New Document." Up to 10 documents can be open at
once.

##### Opening More Than One Document

To open another document while one is already open, use any of these:

- **File \> New (Ctrl + N)** opens a new blank document.
- **File \> Open (Ctrl + O)** opens a file you choose.
- **File \> Recent Document** opens a file you used recently.

The document you open becomes the active document, and keyboard focus
moves to its Print view. The documents that were already open stay open.

If a file in the File \> Recent Document list has been moved, renamed,
or deleted, BrailleBlaster cannot open it. A File unavailable window
asks whether you want to remove the file from the recent documents
list. Select Yes to remove it, or No to keep it in the list.

**Note:** If the only open document is a blank new document that you
have not changed, BrailleBlaster closes it when you open a file.

##### Switching Between Documents

The active document is the one that typing, pasting, saving, printing,
embossing, and every other command act on. To make a different document
active:

- **Keyboard:** Press F6 to go to the next document (the tab to the
  right). Press Shift + F6 to go to the previous document (the tab to the
  left). Both wrap around: F6 on the last document goes to the first
  document, and Shift + F6 on the first document goes to the last
  document. With only one document open, F6 and Shift + F6 do nothing.
- **Menu:** Go to Window \> Next Document or Window \> Previous
  Document.
- **Mouse:** Click the document's tab.

After you switch, keyboard focus goes to the same view you were using in
the document you left: Print, Braille, or Style. If that view is not
shown, focus goes to the Print view. Screen readers announce the view
that receives focus in the newly active document.

F6 and Shift + F6 work from the Print view, the Braille view, and the
Style view. They do not work while a dialog is open, such as the Book
Tree. Close the dialog first.

##### Closing One Document

To close only the active document, go to File \> Close or press
Ctrl + W. You can also click the close button (X) on a document's tab to
close that document. The other documents stay open.

If the document has unsaved changes, BrailleBlaster asks whether you
want to save them before it closes the document.

After a document closes, the document in the next tab to the right
becomes active. If you closed the last tab, the document to its left
becomes active. If you close the only open document, BrailleBlaster
opens a new blank document.

##### Saving and Quitting with Several Documents Open

Each document is saved on its own. File \> Save (Ctrl + S) and File \>
Save As (Ctrl + Shift + S) save only the active document, so switch to
each document you want to save.

When you quit BrailleBlaster (File \> Exit or Alt + F4), it closes the
open documents one at a time. For each document with unsaved changes,
BrailleBlaster asks whether you want to save it. If you choose Cancel,
BrailleBlaster stops quitting and the remaining documents stay open.

#### Navigating Files

BrailleBlaster has many tools to help you successfully navigate through
your file. If you are using a NIMAS file, the {ref}`Book Tree <navigating-a-nimas-file>` is the most useful tool for navigation, but other
tools can be used to navigate any file.

##### Navigating to the Beginning of Your File

Home allows immediate navigation to the beginning of your document.

Go to Navigate \> Home or use the keyboard shortcut (Ctrl + Home). This
places the cursor at the very beginning of the document, before the
first word on the first page.

##### Navigating to the End of Your File

End allows immediate navigation to the end of your document.

Go to Navigate \> End or use the keyboard shortcut (Ctrl + End). This
places the cursor at the end of the file, after the last word on the
last page.

(navigating-through-text-elements)=
##### Navigating Through Text Elements

Each paragraph, heading, list item, or other block of text with its own
style is an element. Moving from one element to the next is a quick way
to review the formatting of your document, because the Style view shows
the style of the element the cursor is in.

- **Next element:** Go to Navigate \> Next Element or use the keyboard
  shortcut (Ctrl + Down). The cursor moves to the beginning of the next
  element.
- **Previous element:** Go to Navigate \> Previous Element or use the
  keyboard shortcut (Ctrl + Up). The cursor moves to the beginning of
  the previous element.

A table counts as one element: Next Element and Previous Element move
past the whole table instead of stopping in each cell.

##### Navigating to a Particular Page

Go to Page allows you to navigate to a specific page in your document.
This is helpful for long documents that are difficult to navigate simply
by scrolling. Alternatively, you can also use the {ref}`Find and Replace <finding-and-replacing-text-and-styles>` feature to search your
document if you are looking for a specific word or type of formatting in
your document.

To navigate to a particular page:

1.  Go to Navigate \> Go To Page or use the keyboard shortcut (Ctrl +
    G).
2.  Select the type of page you want to use to navigate:

![Go To window with Print Page radio button selected](gotopage.PNG "Go To window with Print Page radio button selected")

**Print Page:** The page number normally displayed in the top-right
corner of a braille page.  
**Braille Page:** The page number normally displayed in the bottom-right
corner of a braille page.  
**Ordinal Page:** The page number out of the total number of pages in
your document, regardless of how the print and braille page numbers
appear.

**Note:** If your document has Volume Breaks, you can search for a
specific braille page within a single volume rather than the entire
file.

![Go To window with Volume drop-down highlighted](gotopagevolumes.PNG "Go To window with Volume drop-down highlighted")

3.  Type the desired page number in the textbox and select Go To to complete
    the action.

**Note:** If you have made changes to the page numbers in your file, you
can also quickly navigate to those pages you have changed through the
Page Change List in the Page Number Dialog. See {ref}`Viewing Page Number Changes <viewing-page-number-changes>` for more details.

### Setting Up Your Document

Before getting started on your transcription, there are some basic
settings you might need to adjust in your document, such as which
braille code to use, how the page numbers should appear, how many
braille lines per page, if you need a running head, and so on.

#### Setting Braille Translation

Go to Settings \> Translation Settings

![Settings window; Translation Settings tab with UEB-UNCONTRACTED selected, showing the Contraction Relaxer group](translationsettings.PNG "Settings window; Translation Settings tab with UEB-UNCONTRACTED selected, showing the Contraction Relaxer group")

The default Braille Standard is UEB. The Braille Standard list has these
choices:

- CHEROKEE-PLUS-NEMETH
- SPANISH-US-CONTRACTED
- SPANISH-US
- UEB-PLUS-NEMETH
- UEB-UNCONTRACTED-PLUS-NEMETH
- UEB-UNCONTRACTED
- UEB
- EBAE-UNCONTRACTED (Legacy)
- EBAE (Legacy)

The EBAE choices are older translations and are marked "(Legacy)" in
the list.

(contraction-relaxer)=
##### Allowing Some Contractions in Uncontracted UEB (Contraction Relaxer)

The Contraction Relaxer lets you add UEB contractions to uncontracted
(grade 1) UEB a few at a time. This is useful for readers who are
learning contractions one unit at a time: the braille uses only the
contractions they have learned so far.

The Contraction Relaxer is in the Contraction Relaxer group on the
Translation Settings tab. It only works when the Braille Standard is
UEB-UNCONTRACTED or UEB-UNCONTRACTED-PLUS-NEMETH. For other standards
it is unavailable (dimmed).

To allow some contractions:

1.  Go to Settings \> Translation Settings.
2.  In Braille Standard, select UEB-UNCONTRACTED or
    UEB-UNCONTRACTED-PLUS-NEMETH.
3.  In the Relax Level list, select the last unit the reader has
    learned. Each level includes the contractions of that unit and of
    every unit above it in the list. The levels are:
    - Fully Uncontracted (Grade 1 UEB), which adds no contractions
    - Unit 2: Alphabetic Wordsigns
    - Unit 3: Strong contractions and, for, of, the, with
    - Unit 5: Shortform words ab, ac, af, ag, al, bl, ei, fr, ll
    - Unit 6: Strong groupsigns, wordsigns, and shortform words ch, sh,
      th, wh, ou, st
    - Unit 7: Strong groupsigns and shortform words ar, ed, er, gh, ow,
      ing
    - Unit 9: Dot 5 initial-letter contractions
    - Unit 11: Two-cell punctuation and shortform words
    - Unit 12: Initial letter contractions for dots 4-5, 4-5-6
    - Unit 14: Lower Wordsigns his, was, were, be, in, enough
    - Unit 15: Lower Groupsigns be, con, dis, ea, bb, cc, ff, gg, in, en
    - Unit 17: Final-letter groupsigns
4.  To see which contractions the selected level allows, select View
    Contractions. The Contraction List window opens. Close it to return
    to the Settings window.
5.  Select OK. The document is translated again with the contractions
    you chose.

To go back to fully uncontracted braille, select Fully Uncontracted
(Grade 1 UEB) in the Relax Level list and select OK.

**Note:** The relax level is a BrailleBlaster setting, not part of the
document. BrailleBlaster stores the allowed contractions in the same
local file as translation corrections saved with Save Translation
Locally (see
{ref}`Correcting the Braille Translation <correcting-the-braille-translation>`).
Math contractions are not included.

#### Setting Page Numbering

Go to Settings \> Page Numbers

![Settings window; Page Numbers tab](pagenumbersettings.PNG "Settings window; Page Numbers tab")

Your agency may have different requirements for Page
Numbers. You can choose the placement of both Braille and Print Page
numbers, how you want continuation indicators for your print pages, and
whether you want continuing pages.

(adjusting-page-properties-margins-and-interpoint)=
#### Adjusting Page Properties, Margins, and Interpoint

Go to Settings \> Page Properties

![Settings window; Page Properties tab](pagepropertiessettings.PNG "Settings window; Page Properties tab")

From here you can set your Page Size, Lines Per Page, Cells Per Line,
and Margins of your document. You can also change whether you want your
margins to be represented in inches or by cells or lines.  
The Page Size default is set to 11.5” x 11”; Margin defaults are
top 0.5”, bottom 0.5”, left margin 1.25”, right margin 0.48”.

The option Interpoint can be set to Yes or No. Setting it to Yes
embosses your file on both sides of the page. Setting it to No
embosses single-sided.

Once you have chosen your desired settings for the Translation Settings,
Page Numbers, and Page Properties, you can select OK or Make Default if
you want the changes to be applied to future documents. If you do not
wish to save your changes, select Cancel.

(setting-a-running-head)=
#### Setting a Running Head

The Running Head tool allows you to add a Running Head to your document
on all braille pages except for t1 and braille page 1. The default is
for no running head, as it is not needed for all transcriptions.

1.  Go to Insert \> Running Head. This opens a small window.
2.  The option No Running Head is automatically selected. Select the
    radio button Enter Title and type the Running Head into the textbox.

![Running Head window; Enter Title radio button selected](runninghead.PNG "Running Head window; Enter Title radio button selected")

3.  Select OK to save your changes.

**Note:** Before entering the Running Head, you should confirm that the
running head length fits at the top of the page and works for all print
page numbers as required by [Braille Formats,
2016](https://www.brailleauthority.org/formats/formats2016.html).

### Printing and Embossing

Note that when BrailleBlaster prints, it prints the Print View. When it
embosses, it embosses the braille view. Printing the braille view is not
currently available.

#### Setting Up a Printer

1.  Go to File \> Print or use the keyboard shortcut (Ctrl + P) to open
    the Print window.
2.  Under Select Printer, any printer connected to your computer should
    automatically be listed. However, if your printer does not show up,
    use the Find Printer button.

![Print window; Red arrow pointing at Find Printer button](findaprinter.PNG "Print window; Red arrow pointing at Find Printer button")

3.  Select the Print button to print the Print View of your document.

#### Printing a Document ![Print icon](printicon.PNG "Print icon")

1.  Go to File \> Print or use the keyboard shortcut (Ctrl + P) to open
    the Print window.
2.  Select a printer.
3.  Customize your print job with Page Range and Number of copies.

![Print window; printer from list selected](printmenu.PNG "Print window; printer from list selected")

4.  Click the Print button to send your file to the printer.

(setting-up-an-embosser)=
#### Setting Up an Embosser

1.  Go to Settings \> Embosser Settings to select a default embosser, or
    to add or remove an embosser.

![Settings window; Embosser tab](embossersettings.PNG "Settings window; Embosser tab")

2.  Select Add... to add a new embosser, or select an embosser in the
    list and select Edit... to change it. The Edit embosser configuration
    window opens.

![Edit embosser configuration window](editembosser.PNG "Edit embosser configuration window")

3.  Complete the fields in the Edit embosser configuration window to
    configure your embosser profile. Each field is described in
    {ref}`Edit Embosser Fields <edit-embosser-fields>` below.

4.  Click OK to complete your embosser profile set up or click Cancel to
    close the window without saving any changes.

(edit-embosser-fields)=
##### Edit Embosser Fields

**Name:** The name can be as long as you want to identify the embosser,
but BrailleBlaster only displays a limited number of characters.

**Embosser Device:** Select your embosser of choice from the drop-down
list of all available printers and embossers.

**Embosser Manufacturer:** Select your embosser’s manufacturer from the
following choices. Listed after each manufacturer are the available
models.

- APH:
  - PixBlaster
  - PageBlaster
- ViewPlus Technologies:
  - EmBraille
  - Columbia
  - Delta
  - Premier
  - Elite
  - Emprint
  - SpotDot
  - Max
  - Cub
  - Cub JR
- Generic: Three options are available.
  - Text only: This option is used if your embosser model is not
    supported by a specific driver. BrailleBlaster assumes that the page
    size, margins, interpoint, and other settings have been set on the
    embosser itself.
  - Text with margins: This option is similar to the Text only option,
    except that extra spaces are added in the braille to create margins.
  - Graphics Embosser: This option is for embosser models that support
    graphics embossing. This feature is in beta and, therefore, not
    fully supported across all possible models. It is supported by the
    ViewPlus family of embossers.
- IRIE:
  - Braille Buddy
  - Braille Sheet 120
  - Braille Trac 120
- Index Braille:
  - Basic-D V5
  - Basic-D V4
  - Everest-D V5
  - Everest-D V4
  - BrailleBox V5
  - BrailleBox V4
  - Fanfold V5
- Enabling Technologies:
  - Phoenix Gold
  - Phoenix Silver
  - Cyclone
  - Trident
  - BookMaker
  - Braille Express
  - Thomas
  - Thomas Pro
  - Juliet Classic
  - Juliet Pro
  - Juliet Pro60
  - ET
  - Romeo Attache
  - Romeo Attache Pro
  - Romeo Pro50
  - Romeo 25
  - Romeo 60
  - Juliet 120
- Braillo:
  - Braillo 200
  - Braillo 400S
  - Braillo 400SR
  - Braillo 600
  - Braillo 600SR
  - Braillo 270

**Note:** If you do not know your embosser’s manufacturer, it is
recommended you select Generic.

**Embosser Model:** Select from the available Embosser models, listed
above. This varies depending on which manufacturer you chose.

##### Advanced Embosser Options

The options available on the advanced tab depend upon the model of
embosser selected. These advanced options allow working around various
issues with specific embossers and normally should be left at their
default values. You may be asked to alter the advanced options if you
contact support regarding an embosser issue.

Currently advanced options are only available for the generic “Text
only” and “Text with margins” embosser models. Below is a list of the
advanced options.

- Add margins (true, false)
- Pad page (true, false)
- Form feed on full page (true, false)
- End of line (open byte string)
- End of page (open byte string)
- Header (open byte string)
- Footer (open byte string)

For the options which accept byte string values, you should enter text
representing the bytes to be sent to the embosser for that option. For
most ASCII characters you can just type the character itself. However,
for characters which may not be easy to type, there are a few escape
sequences which are given in the following list.

- \\ to enter a backslash.
- \r to enter carriage return
- \n to enter new line.
- \t to enter tab.
- \f to enter form feed.
- \x followed by two hexadecimal characters to enter any byte. For
  example, to enter the byte with hexadecimal value 1B (sometimes known
  as escape) you would enter \x1b into the option.

#### Embossing a Document ![Emboss icon](embossicon.PNG "Emboss icon")

After completing the steps in {ref}`Setting Up an Embosser <setting-up-an-embosser>`, you can begin the process of embossing your file.

1.  Go to File \> Emboss or use the keyboard shortcut (Ctrl + E) to open
    the Emboss window.

![emboss menu](embossmenu.PNG "emboss menu")

**Note:** If you have not embossed in BrailleBlaster before, you are
prompted to set up a profile for your embosser. See {ref}`Setting Up an Embosser <setting-up-an-embosser>`.

2.  Select your embosser, the number of copies you wish to emboss, as well
    as the page range (All or a range between 1 and the final page of the
    document).

**Note:** You can change the embosser settings at any time by clicking
the Manage Embossers button, which opens the {ref}`Embosser Settings <setting-up-an-embosser>` window.

3.  Click OK to emboss or click Cancel to close the window.

## Automated Features and Tools

### Working with Tables

The Table tool and Table Editor in BrailleBlaster can help you create
and reformat braille tables.

(inserting-creating-an-unformatted-table)=
#### Inserting/Creating an Unformatted Table

To create a table manually:

1.  Place the cursor where you want the table to begin.
2.  Go to Insert \> Table, which opens the Table Editor screen.

![table editor window](inserttable.PNG "table editor window")

3.  In the lower right corner of the screen there are two textboxes labeled
    Rows and Columns. The default is 3 rows and 3 columns, but you can add
    or remove rows and columns by entering the number of Rows and Columns
    you want your table to have.

4.  Begin adding the text for each entry.

5.  (Optional step) To add Emphasis or a different Translation, use the
    drop-down menus from the toolbar.

Tools: You can Swap Columns and Rows for better table fit; Add Emphasis
to All or Add Math Translation to All to change all entries at once; or
Remove All Emphasis from the table if emphasis is not necessary.

Emphasis: You can use any of the forms of Emphasis that are found in the
Emphasis toolbar in BrailleBlaster’s main window and apply them to text
in the table.

Translation: You can use Direct Translation, Uncontracted Translation,
or Math Translation to change the braille translation to suit your
needs.

- Direct Translation is used when you have or need ASCII,
  pre-translated braille. An example would be \#id for number sign 14.
  This translation type is used to force the translation type using [ASCII
  braille](https://en.wikipedia.org/wiki/Braille_ASCII).

- Uncontracted Translation is used when you need the braille to appear
  without any braille contractions. It still uses your currently
  selected translation table, just without contractions.

- Math Translation is used when you need to create linear math. For
  this BrailleBlaster uses [ASCII Math](https://asciimath.org/).

- Six Key Mode lets you type braille into the table entries with the
  keyboard keys FDS and JKL. Turn it on or off with Translation \> Six
  Key Mode or the keyboard shortcut (Alt + X). It is the same setting
  as Tools \> Six Key Mode in the main window, so turning it on or off
  in one place changes both. See
  {ref}`Entering Braille Directly into a Document <entering-braille-directly-into-a-document>`.

Note: The keyboard shortcuts for creating Emphasis and making
Translation changes are the same in the Table Editor as they are in the
{ref}`Print View <toggle-views>` of BrailleBlaster.

6.  Check that the Table type in the lower left corner of the window is on
    Auto and select Save. Your table is automatically formatted into the
    style type of table BrailleBlaster thinks is the best fit for the amount
    and length of the information in your table.

#### Creating Formatted Tables

BrailleBlaster can automatically create many types of tables, which can
be selected from the drop-down menu labeled Table type in the lower left
corner. These are arranged to match the formatting of tables outlined in
[Braille Formats
2016](https://www.brailleauthority.org/formats/formats2016.html).

##### Make a Simple Table

The Simple table style sets the table to display as a standard braille
table with columns and rows and a line separator beneath each column
heading.

![simple table; print example](simpletableprint.PNG "simple table; print example")  
![simple table; braille example](simpletablebraille.PNG "simple table; braille example")

##### Make a Listed Table

The Listed table style changes the table format so that the Row fields
become Cell 5 Headings while information in the Column Heading fields
becomes the first part of each listed item, followed by a colon, which is
inserted automatically. Information in the column fields is added after
the colon for each appropriate list item.

![listed table; print example](listedtableprint.PNG "listed table; print example")  
![listed table; braille example](listedtablebraille.PNG "listed table; braille example")

##### Make a Stairstep Table

The Stairstep table creates a table format where each row is represented
as a collection of text with indentions so that each column of the table
is set at a different margin.

![stairstep table; print example](stairsteptableprint.PNG "stairstep table; print example")  
![stairstep table; braille example](stairsteptablebraille.PNG "stairstep table; braille example")

##### Make a Linear Table

The Linear table format places the Column Headings in a Transcriber’s Note before the text and
each row is put into a linear list separated by colons and semicolons.

![linear table; print example](lineartableprint.PNG "linear table; print example")  
![linear table; braille example](lineartablebraille.PNG "linear table; braille example")

#### Editing Tables

Any changes to the text within a table must occur within the Table
Editor, whether it is simply correcting a typo or adding columns and
rows, as the text cannot be edited in the Print View. To use the Table
Editor, the cursor must be placed inside text designated as a table.
Otherwise, BrailleBlaster generates the error message “Cursor is not on
table.” Some of the features can be used for any table, while others are
specific to each table type.

##### Adding or Removing Emphasis

Within the Table Editor, any text can be changed to appear with
Emphasis. You can add Emphasis by highlighting text in the table then
selecting the type form from those listed in the menu.

![emphasis window with type list](tableemphasis.PNG "emphasis window with type list")

If all of the text in the table needs emphasis added, you can go to
Tools \> Add Emphasis To All and choose from those same options. If
emphasis needs to be removed from part of the text, select the text and
apply the emphasis again. If the entire table is emphasized but should
not be, you can remove all the emphasis at once if you go to Tools \>
Remove All Emphasis.

##### Changing the Table Translation

You can change the translation of the table by highlighting text in the
table then selecting the preferred Translation from the menu: Direct,
Uncontracted or Math. If the entire table needs to appear as math, go to
Tools \> Add Math Translation to All.

##### Edit a Simple Table

When the Simple table style is applied, a button appears to the right of
the drop-down menu labeled Simple Table Options.

1.  Open the Simple Table Options. This opens a window with several
    tools for customizing your table:  
    ![simple table options window](simpletableoptions.PNG "simple table options window")
    - Cells between columns: Choose either 2 cells between each column
      or 1 cell between each column. The default is 2.
    - Guide dots: Controls whether guide dots appear after material in
      columns. Choose either Enabled or Disabled. The default is
      enabled. When enabled, guide dots are only added where at least
      two fit, and they are left out after an entry that runs over
      onto another line. The exception is the first column when Row
      headings is enabled: there, the dots follow the last line of the
      entry. An empty cell in the last column is filled with guide dots
      across the width of the column.
    - Row headings: Controls whether information in column 2 and beyond
      appears on the same line as any runovers in column 1. When
      enabled, materials in column 2 and beyond begin on the same line
      as the runover of the heading in column 1. When disabled, material
      in column 2 and beyond begins on the same line on which the heading
      starts. The default is enabled.
    - Columns widths: Allows control over the cell width of individual
      columns. Choose either default or custom. With default, each
      column is as wide as its widest entry. If the columns do not fit
      on the line at that width, BrailleBlaster makes them narrower so
      the entries and headings fit on as few lines as possible, never
      narrower than the longest word in the column. When custom is selected,
      a set of editable fields appears below the drop-down menu, showing
      each column in the table. (More about column widths following step
      2.)
2.  Click Ok to return to the Table Editor.

About Column Widths: In each field, the number displayed represents the
number of braille cells that column takes up. Between each column is a
number in parentheses, either a (1) or a (2). This number represents the
number of Cells between columns. The fields can be edited to change the
width of each column as desired.

The text Total Width: “X” is shown below the fields, where “X” is the
total number of cells the columns, and the spaces between them, occupy
on the braille page. This number automatically changes as the column
widths are changed. This can be useful to ensure custom column widths do
not exceed the width of the braille page.

##### Edit a Listed Table

When the Listed table style is applied, a button appears to the right of
the drop-down menu labeled Create Transcriber Note Heading.

![table editor window; listed table; create transcriber note heading indicated with red arrow](tablelistedTN.PNG "table editor window; listed table; create transcriber note heading indicated with red arrow")

To edit a Listed table:

1.  Select the Create Transcriber Note Heading button. This action adds
    a text field to the top of the Table Editor allowing you to create a
    Transcriber’s Note
    explaining the format of your table.
2.  The 7-5 text field is set to the default text: “Print format is
    changed. Row headings are blocked in cell 5; column headings begin
    in cell 1. All headings are repeated for clarity. A colon separates
    headings from table entries.” This text can be edited to fit your
    document needs, and appears with 7-5 margins.

![table editor window; listed table; TN heading example](listedtableTN.PNG "table editor window; listed table; TN heading example")

3.  Click Ok to return to the Table Editor.

##### Edit a Stairstep Table

When the Stairstep table style is applied, a button appears to the right
of the drop-down menu labeled Create Transcriber Note Heading.

To edit a Stairstep table:

1.  Select the Create Transcriber Note Heading button.
2.  Edit using the text fields in the Table Editor to explain the format
    of your table.

![table editor window; stairstep table; remove transcriber note heading selected](stairsteptableTN.PNG "table editor window; stairstep table; remove transcriber note heading selected")

7-5: This first field with 7-5 margins is for the Transcriber’s Note
that precedes the table, informing the reader of the Stairstep format.
The text defaults to “Table changes as follows:” but may be edited as
needed.

1-1, 3-3, 5-5, etc.: These next fields proceed in the standard Stairstep
format. Each of these fields can be edited as needed.

3.  Click Ok to return to the Table Editor.

##### Edit a Linear Table

When the Linear table style is applied, a button appears to the right of
the drop-down menu labeled Create Transcriber Note Heading.

To edit a Linear table:

1.  Select the Create Transcriber Note Heading button.
2.  Edit using the two text fields in the Table Editor to explain the
    format of your table.

![table editor window; linear table; remove transcriber note heading selected](lineartableTN.PNG "table editor window; linear table; remove transcriber note heading selected")

7-5: This field is for the transcriber’s note with 7-5 margins informing
the reader that the table format is changed.

1-3: This field with 1-3 margins is for the explanation of the column
heading order. By default, the text of the column headings is
automatically placed here in order, from left to right, with a colon
following the first column heading and a semicolon following each
additional heading.

3.  Click Ok to return to the Table Editor.

#### Reformatting Tables

It is possible to reformat your table to another style type. There are
two ways to reformat: Reformat Table and Advanced Reformat.

To reformat a table:

1.  Go to Actions \> Reformat Table.
2.  A pop-up window opens that reads “Reformatting a table will convert
    the table formatting to plain text. Are you sure you want to
    continue?” Click Yes to continue or No to cancel.
3.  When Yes is clicked, a new window opens, displaying a list of
    styles. Select a style to have all the table text reformatted into
    that style.  
    ![Select window to reformat table](reformattable.PNG "Select window to reformat table")
4.  Click Ok to confirm the style choice and reformat that table into
    normal text.

**Advanced Reformat** functions the same way as Reformat Table, but it
allows each field of the table to have a different Style applied to it
when the table is reformatted. The text from each cell of the table
appears and you designate the styles individually.

![Select window for advanced reformat of tables](advancedreformattable.PNG "Select window for advanced reformat of tables")

If you decide you do not want to present information in a table, you can
also remove the table completely. Within the Table Editor, go to Actions
\> Delete Table. The text of the table is completely removed from the
Print View.

(line-numbering)=
### Line Numbering

Line Number Tools adds a set of options to the toolbar for inserting
line numbers into your document. This tool is primarily used for line
numbered Prose, but it can be used for poetry as well. If you are using
a NIMAS file and line numbers are present, BrailleBlaster may have
automatically numbered the lines. If it did not, it is because the line
numbers are not formatted as such in the original file.

#### Inserting Line Numbers

In order for BrailleBlaster to recognize the line numbers, the text in
which they appear must first be wrapped in the Prose tag. This must be
done in order for line numbers to show up in the Print and Braille
Views. If you are adding line numbers to poetry, use the Poetic Stanza
tag instead of the Prose tag when going through the line numbering
process.

To insert a line number to Prose:

1.  Go to Tools \> Line Number Tools. This action adds the Line Number
    Tools to the toolbar.
2.  In the Style View or Breadcrumbs, select the text where you want the
    line numbers displayed, or you can highlight the text in the Print
    View.
3.  To add the Prose tag, click the Wrap Prose button in the Line Number
    Tools toolbar OR use the keyboard shortcut (Ctrl + F2).  
    **Note:** Wrap Prose does not affect the text other than allowing it
    to display line numbers.

4.  Choose how to number the lines using either the Line Number or Increment
    by fields:

Line Number: Use this field to set the initial line number for your
text. Line numbers cannot have more than 10 digits. The default is 1.

Increment by: This field allows you to set the increment by which all
lines are numbered after adding the first line number. The default is 1.

**Example:** With the Increment by field set to 5, each time you insert
a line number after the first, the number increases by 5. So you have 5
for the second line number, 10 for the third, 15 for the fourth, and so
on.

5.  Select Insert OR use the keyboard shortcut (F2) to place those line
    numbers in the text.

#### Editing Line Numbers

If you need to edit or remove a line number, the Edit Line Number tool
on the Line Number Tools toolbar can make those changes.

To edit a line number:

1.  Click on the text that contains the line number you want to edit.
2.  Select Edit Line Number from the Line Number Tools toolbar OR use
    the keyboard shortcut (Ctrl + Shift + F2). This action opens a window
    for editing the line number.
3.  Type the new number in the text field, or delete it to remove the
    line number completely.
4.  Click Apply to save the change.
5.  Click Previous or Next to cycle through the other line numbers in
    the wrapped section of text and edit as needed. Clicking these
    buttons also applies any changes you have made to the line numbers.

**Note:** If BrailleBlaster cannot find any more line numbers, the Edit
Line Number window automatically closes.

6.  Click DONE, which closes the dialog.

### Making Math

BrailleBlaster uses ASCII Math to create mathematical equations. If you
are unfamiliar with ASCII Math, you can visit [asciimath.org](https://asciimath.org/)
for a better understanding of how it works.

BrailleBlaster provides support for both UEB Technical Material and UEB
in Nemeth Contexts. You can select your default math translation table
from the Settings \> Translation Settings menu item.

Document types that are supported by Pandoc and include LaTeX are also
supported by BrailleBlaster. LaTeX documents opened in BrailleBlaster
maintain formatting, math, and so on from the original document and do
not require LaTeX software to be installed on the system.

In some cases there may be packages or specific LaTeX notation not
supported by BrailleBlaster. If you encounter this, we suggest that you
convert the document to HTML using another application, and then open
the HTML file in BrailleBlaster. TeX4ht is an example of a
LaTeX-to-HTML conversion tool. It integrates with the standard LaTeX
compiler, thus offering very good LaTeX support.

**Note:** XHTML files produced by TeX4ht have the .xht file extension.
BrailleBlaster opens .xht files directly, so you do not need to rename
them.

To install and use TeX4ht, go to the website [Producing HTML and MathML
from LaTeX by using
tex4ht](https://www.access2science.com/latex/tutorial_txht.xhtml).

#### Editing Math

When transcribing Math material, it is helpful to first turn on the Math
toolbar icons.

Go to View \> Toolbar \> Math. When Math is checked, new icon buttons
appear to help speed up your transcription.

##### Change to Math Translation

Whenever you need to designate that text should appear as Math, you can
get to the Toggle Math Translation tool in multiple ways and easily make
the changes.

To get to the Toggle Math Translation tool:

1.  Select the text you want to designate as Math.
2.  Go to Math \> Toggle Math Translation; or use the keyboard shortcut
    Ctrl + M; or right-click and select Math from the context menu.

Your Math text appears highlighted bright pink in the Print view.

##### Add Nemeth Indicators

For Nemeth within UEB contexts, you need to insert Nemeth Indicators
throughout your document, which you can add either blocked or inline
depending on your needs.

1.  Select the text you want to appear between the Nemeth Indicators.
2.  Go to Math \> Nemeth Block or Nemeth Inline

The Nemeth Indicators now appear on the line before and the line after
your Nemeth material if you chose Nemeth Block, or they appear before
and after the Nemeth material separated only by a space if you chose
Nemeth Inline.

##### Add Numeric Passages

For UEB Technical Material you may need to use a Numeric Passage in your
document, which you can add either blocked or inline, depending on your
needs.

To add numeric passages:

1.  Select the text you want to appear within the Numeric Passage.
2.  Go to Math \> Numeric Passage Block or Numeric Passage Inline.
    - Choosing Numeric Passage Block places the Numeric Passage on the
      line before and the line after your UEB Technical material.
    - Choosing Numeric Passage Inline places the Numeric Passage before
      and after the UEB Technical material separated only by a space.

##### Add Numeric Spaces to a Series of Numbers

You can create a numeric series by using the Numeric Series tool as
described:

1.  Highlight the text you want to be a numeric series.
2.  Go to Math \> Numeric Series.

This action places dot 5s where the spaces previously were. If there
are two spaces, there are two dot 5s.

##### Get Math Help

You can also access the Math Help at any time. Go to Math \> Math Help.
This action opens a quick list of definitions for the Math tools and the
button icons.

![math help window](mathhelpmenu.PNG "math help window")

#### Making Linear Math

The ASCII Math Hub makes it easier to enter or edit unfamiliar math
equations in a linear format.

![ASCII math hub window](ASCIImathhub.PNG "ASCII math hub window")

To make a linear equation:

1.  Go to Math \> ASCII Math Hub.
2.  From here, you can select various types of equations and mathematical
    symbols, which are organized into tabs. You can show or hide these
    tabs by using the Show Tabs option in the ASCII Math Hub toolbar and
    selecting the tabs you want to view. The tabs include:
    - Operation Symbols: A list of mathematical symbols used in an
      operation (e.g., division sign, multiply, union, etc.).
    - Miscellaneous Symbols: A list of a variety of symbols frequently
      used in many types of mathematical notation (e.g., absolute value,
      angle, plus minus, etc.).
    - Relation Symbols: A list of symbols that show the relationship
      between two parts of an equation (e.g., equals, greater than,
      proportional to, etc.).
    - Greek Symbols: A list of Greek letters (e.g., alpha, beta, capital
      delta, etc.).
    - Logical Symbols: A list of symbols commonly used in notations of
      logical expressions (e.g., true, there exists, if and only if,
      etc.).
    - Grouping Symbols: A list of symbols used for grouping within
      mathematical equations (e.g., left and right braces, left and
      right brackets, left and right curly braces, etc.).
    - Arrows: A list of arrows that can be used in mathematical equations
      (e.g., double left arrow, down arrow, double right left arrow,
      etc.).
    - Accents: A list of accents that may appear in mathematical
      contexts (e.g., combining circumflex, dot x, double dot x, etc.).
    - Functions: A list of function abbreviations used in mathematical
      equations (e.g., cosine, cotangent, cosecant, etc.).
    - Special: Contains column vectors, complex subscripts, matrices,
      and script order templates.
    - Examples: A list of common mathematical operations shown in ASCII
      Math and in an image for user convenience (e.g., complex fraction,
      exponent, overbar, etc.).
    - Search: Here you can search for an ASCII Math symbol by typing it
      into the textbox and clicking OK.

3.  Select the Insert button to put your text in BrailleBlaster.

4.  (Optional step) Choose Replace Current Math to replace a previous entry
    of math that was made with your current entry. Select Previous Math or
    Next Math to navigate through the math elements in your document.

**Note:** BrailleBlaster handles spaces the same way as standard ASCII
Math. Spaces you type between symbols only separate them and do not
appear in the math, so `x + y` and `x+y` give the same result. To put a
space in the math, type a backslash followed by a space (`\ `), for
example `a\ b`. Earlier versions of BrailleBlaster handled spaces the
opposite way, so check the spacing when you edit math made in an earlier
version.

**Note:** You can also make the ASCII Math Hub full screen by choosing
Full Screen in the Settings drop-down menu.

**Note:** Any math that you enter using the ASCII Math Hub is
highlighted in bright pink in the Print View.

**Note:** Font Size can be increased or decreased by pressing the
Plus(+) or Minus(-) buttons next to where it says Font Size.

#### Making Spatial Math

To create or edit spatial math in BrailleBlaster, open the Spatial Math
Editor.

**Note:** You cannot edit spatial math in the Print View. Instead, place
your cursor in the spatial math you want to change, open the Spatial
Math Editor, and make any changes needed.

![spatial math editor window](spatialmatheditor.PNG "spatial math editor window")

To create spatial math:

1.  Go to Math \> Spatial Math Editor.
2.  Select the Container Type, or type of spatial math, you want to
    create in the menu. The options are:
    - Number Line Editor
    - Matrix
    - Math Templates
    - Regular Text

##### Set Up Spatial Math

Some fields are available no matter what container type you have chosen.
Container-specific settings appear under the settings menu after you
have selected that Container Type. There are general setting options and
buttons to review before entering your spatial math.

Settings: These change based on your container type and translation. They
allow for Nemeth Passage Indicators, Grade 1 Passage, or Numeric
Passage Indicators to be applied inline for the translation it is set
on.

![spatial math window; row and column example](spatialmathrowandcolumn.PNG "spatial math window; row and column example")

**Row:** Allows you to customize the rows needed for your Spatial Math
with three buttons:

Previous: Allows you to move to the previous number in the list.

Next: Allows you to add more rows or move to the next row number in the
list.

Delete: Removes a row from list.

**Column:** Allows you to customize the columns needed for your Spatial
Math with three buttons:

Previous: Allows you to move to the previous number in the list.

Next: Allows you to add more columns or move to the next column number
in the list.

Delete: Removes a column from list.

**Insert:** Places your new Spatial Math into your file where your
cursor is placed or updates your previously created Spatial Math
according to your edits.

**Cancel:** Closes the window without saving any changes.

##### Editing Math Number Lines

Before you enter your Number Line information in the Spatial Math Editor,
review the settings to ensure the best translation.

###### Settings Specific to Number Lines

- Reduce Fraction: Automatically reduces the fractions on your number
  line. If you want the same denominator to appear across the number
  line, do not use Reduce Fraction.

**Example:** If your number line is labeled 0 to 1 with an interval of
¼, the Reduce Fraction option would make your number line read: 0, ¼, ½,
¾, and 1, rather than 0, ¼, 2/4, ¾, and 4/4.

- Beveled Fraction: Sets the fraction lines in your number lines to a
  Beveled Fraction, which is a diagonal line in print. Beveled Fractions
  in UEB use the general fraction line; Nemeth uses the diagonal line.

![beveled fraction example](spatialmathbeveledfraction.PNG "beveled fraction example")

- Add Arrows to Line: Puts arrows on the beginning and end of your
  number line.

- Stretch Across Page: Stretches the number line across the entire
  braille page. By default, BrailleBlaster tries to use the minimum
  number of cells to fit your number line on the page.

- Remove Leading Zeros: When your number line has decimals, Remove
  Leading Zeros omits the zeros that appear before the decimal. For
  example, 0.5 appears as .5 in braille.

- Number Line View: Sets whether your number line appears as math or
  plain text:
  - Math Entry: Allows a sequential number line to be put in according
    to your needs.
  - User Text: Allows you to enter text instead of math for the labeled
    tick marks on the number line. This adds the option Line Marker,
    which allows up to 10 markers along the number line.

- Interval/Points: Creates either Points along the number line or an
  Interval along a segment of the number line.
  - Points: Creates points along the number line
  - Interval: Creates a line segment on the number line
  - None: Removes any Intervals or Points from the number line

- Start Interval Type: Inserts a symbol at the start of your line
  segment. Your options are:
  - Empty Circle:  
    ![start interval type; empty circle example](spatialmathstartintervalempty.PNG "start interval type; empty circle example")
  - Full Circle:  
    ![start interval type; full circle example](spatialmathstartintervalfull.PNG "start interval type; full circle example")
  - None:  
    ![start interval type; interval none example](spatialmathstartintervalnone.PNG "start interval type; interval none example")

- End Interval Type: Creates a symbol at the end of your line segment.
  Your options are:
  - Empty Circle:  
    ![end interval type; empty circle example](spatialmathendintervalempty.PNG "end interval type; empty circle example")
  - Full Circle:  
    ![end interval type; full circle example](spatialmathendintervalfull.PNG "end interval type; full circle example")
  - None:  
    ![end interval type; interval none example](spatialmathendintervalnone.PNG "end interval type; interval none example")

###### Create a Number Line

BrailleBlaster calculates your number line automatically as long as the
fields are filled in using numbers that make sense mathematically:

- Count By: The amount you want each number on the number line to
  increase by.
- Line Start: The first number of your number line.
- Line End: The last number of your number line.
- Interval Start: The first number of your line segment.
- Interval End: The last number of your line segment.

Once you have filled out these fields, select Insert and the math is put
into your file at the location of the cursor.

##### Editing Matrices

Before you enter your Matrix information in the Spatial Math Editor, review
the settings to ensure the best translation.

###### Settings Specific to Matrices

- Translation: Allows you to choose the type of Translation for your
  Matrix:
  - Uncontracted
  - Direct
  - ASCII Math
  - Literary

- Add Ellipsis to Blank Cells: Automatically adds ellipses to blank
  spaces in your Matrix.

- Grouping Device: Allows you to change which grouping indicator
  encloses your Matrix cells. The options include:
  - Bracket
  - Parentheses
  - Brace
  - Vertical Bar
  - Big Bracket
  - Big Parentheses
  - Big Brace
  - Big Vertical Bar

- Wide Overflow Style: Automatically used when you enter large amounts
  of text in the Matrix cells or there are many Matrix cells.
  BrailleBlaster detects when a Matrix is too large to fit on one
  braille page and formats your text based on your overflow style and
  how you set up your document in {ref}`Page Properties <adjusting-page-properties-margins-and-interpoint>`. You have two overflow options:
  - Block and Blank Line: Makes each cell of the Matrix into a block
    with the overflow of text appearing vertically in the block.
  - Indent Columns: Formats each of the Matrix columns into a block and
    indents each column by two braille cells.

  **Note:** If you have the Indent Columns option selected, but only one
  cell is too long for a braille page, BrailleBlaster overrides this with
  Block and Blank Line formatting in order to fit the Matrix on the page.

- Row & Column: Customizes the number of rows and columns for each
  Matrix, up to 9 for each.

##### Using Math Templates

With Math Templates you can add Identifiers, Operators, and Operands to
your equations and customize them to fit your needs.

###### Settings Specific to Math Templates

Before you enter your Math Template information in the Spatial Math Editor,
review the settings to ensure the best translation.

- Template Type: Changing your template type changes the layout of the
  boxes where you enter your text. The three template types are:
  - Simple Template
  - Fraction Template
  - Division Template

- Operator: Allows you to change the operation sign you want to use in your
  equation. You can also change your operator from the drop-down menu of
  the text area.
  - Plus
  - Minus
  - Multiply

- Operands: Customizes the number of operands in your equation, up to
  20.

- Solution: Allows you to enter the solution for the equation to your
  template.
  - False: No solution is shown.
  - True: You can enter the solution, which is shown.

##### Making Grids with Regular Text

You can make a grid out of any text and can customize the position of
that grid.

###### Settings for Regular Text

Before you enter your grid information in the Spatial Math Editor, review the
settings to ensure the best translation.

Vertical Alignment: Aligns your grid entries vertically with options:

- Top
- Center
- Bottom

Horizontal Alignment: Aligns your grid entries horizontally with
options:

- Right
- Center
- Left
- Trim

### Working with Tactile Graphics

(creating-blank-space-for-a-tactile-graphic)=
#### Creating Blank Space for a Tactile Graphic

An image placeholder is a set of blank lines that leaves room for a
tactile graphic within the text. Each image placeholder is linked to an
image file and has alt text that describes the image. You create and
edit image placeholders in the Image Manager.

To insert an image placeholder:

1.  Place your cursor where you want to insert the blank lines.  
    **Note:** The blank lines are inserted into the document before the
    cursor.

2.  Go to Insert \> Image Manager. This action opens the Insert Image
    Placeholder window.

3.  In the textbox labeled Number of lines, type the number of blank
    lines you need for the graphic. The label shows the largest number
    you should use, for example Number of lines (\<25):. This number is
    the number of braille lines on a page with your current page
    settings, so it changes when you change the page size or margins.
    Type a number smaller than it so the graphic fits on one page.

4.  Select the Select Image button. In the window that opens, choose the
    image file on your computer and select Open. Only files ending in
    .jpg, .jpeg, .png, .pdf, or .svg are shown. The full path of the file
    you chose appears in the window. Until you choose a file, it says No
    image selected.

5.  In the Alt Text textbox, type a description of the image.

6.  Select Insert to add the image placeholder, or select Cancel to go
    back to the document without making any changes.

All three are required: the number of lines, an image, and alt text. If
one is missing when you select Insert, BrailleBlaster shows this
message: “Please provide a number of lines, an image path, and alt text
to insert an image placeholder.”

See also the sections on {ref}`Creating Facing Pages <creating-facing-pages>` and {ref}`Adding Blank Pages <adding-blank-pages>`, as these
are important for adding tactile graphics to interpoint documents.

(attaching-images-to-image-placeholders)=
#### Attaching Images to Image Placeholders

The Insert Image Placeholder window also lists every image placeholder
in the document by its file name. Use the list to find and change an
image placeholder you have already inserted.

To change an image placeholder:

1.  Go to Insert \> Image Manager.

2.  In the list of images, double-click the image you want to change.
    BrailleBlaster moves the cursor to that image placeholder and fills
    in its number of lines, image path, and alt text. The Insert button
    changes to Update.  
    **Note:** If your cursor is already on an image placeholder when you
    open the Image Manager, the button is labeled Update from the start.

3.  Change the number of lines, use the Select Image button to choose
    a different image, or edit the alt text.

4.  Select Update to save your changes, or select Cancel to close the
    window without changing the image placeholder.

To view the image attached to an image placeholder, hold down Ctrl and
click the image placeholder in the document (Ctrl + Click). The image
opens in the program your computer uses for that type of file.

When you save the braille as a PEF file (File \> Export \> Save
BRF/PEF), the images attached to image placeholders are included in the PEF file, in the
space the blank lines leave for them. The braille and graphics can also
be embossed together to a supported embosser. Currently, only ViewPlus
graphics embossers are supported; however, more are planned for the
future.

## Other Editing Tools and Features

(formatting-styles)=
### Formatting Styles

Styles are an integral part of the transcription process. Giving text
elements different styles distinguishes how the print is formatted,
providing clarity for the braille reader.

(viewing-applied-styles)=
#### Viewing Applied Styles

By using Breadcrumbs and the Style View you can see what kinds of styles
are applied to the text and how the text is grouped.

##### Viewing Style Containers

Breadcrumbs is a feature that shows what styles are applied to sections
of the text. Like a trail of breadcrumbs, it shows every style used
leading up to that specific piece of text.

1.  Go to View \> Toggle Views \> Breadcrumbs. This makes Breadcrumbs
    visible in the bottom section of the toolbar.
2.  Breadcrumbs shows different levels of styles that have been applied
    to a piece of text. Clicking on one of the section buttons
    highlights everything within that style level.

##### Viewing Styles in the Main Window

Within the default Settings, the Style View for BrailleBlaster is
located at the left-most section of the document view. This view shows
what style has been applied to the selection of text in the Print View.
This is helpful for viewing types of formatting in the document. The
Style View also shows the label Page Break on the last blank line before
each page break added with Edit \> Page Break (Ctrl + Enter). You can
change where this view is located on the screen, as well as turn it on
and off. See {ref}`Toggle Views <toggle-views>` for details.

#### Applying Styles

BrailleBlaster’s formatting is contextual, and the Styles conform to the
rules laid out in [Braille Formats
2016](https://www.brailleauthority.org/formats/formats2016.html). How
each style functions in BrailleBlaster is detailed in the {ref}`Style Appendix <appendix-a-formatting-styles>`.

To apply a style:

1.  Place your cursor in an element OR highlight a section of text where
    you want to apply a style.
2.  Go to Styles and select the style you want the element to have OR
    select the desired style from the toolbar buttons.
3.  Once selected, that style is applied to the text.

##### Repeating the Last Used Style

The Repeat Last Style tool is used to continuously apply the last used
style to new text elements.

To repeat the last style:

1.  Place your cursor in an element OR highlight a section of text where
    you want to apply a style.
2.  Go to Styles \> Repeat Last Style or use the keyboard shortcut
    (Ctrl + R).
3.  The style last applied to the previous element is now applied to the
    current element.

**Note:** If no style has been applied, and this feature is used, a
pop-up opens letting you know there is no style to repeat.

(removing-a-style)=
##### Removing a Style

In BrailleBlaster, you can replace any style with another style from the
Style toolbar, but there is a tool that allows you to remove certain
styles from a text element in one simple step. Unwrap Element allows you
to remove certain styles, including List, Poetic Stanza, Box, Full Box,
and Prose.

To remove a style:

1.  Have Breadcrumbs displayed in the toolbar. See {ref}`Viewing Applied Styles <viewing-applied-styles>` for instructions on how this is
    done.
2.  Place your cursor on the text you want to Unwrap.
3.  Select the container button for the element in Breadcrumbs. The text
    is now highlighted.
4.  Go to Tools \> Unwrap Element.

**Note:** In some cases, Unwrap Element may be grayed out or unavailable
to select. If this occurs, you must apply another style instead of using
this tool.

5.  After selecting Unwrap Element, the text is formatted as Body Text, the
    default style in BrailleBlaster, which presents text as indented
    paragraphs with margins of 3-1.

##### Adjusting the Number of Style Levels

You can adjust the number of Style Levels that appear for each style
with multiple levels. The default number of levels displayed is five,
but you might find you need fewer or more levels. BrailleBlaster can
show up to eight.

To adjust the number of styles:

1.  Go to Styles \> Configure \> Style Levels.
2.  Select the number of levels that you wish to view in the drop-down
    menus in the Styles toolbar.

(configuring-style-loadouts)=
##### Configuring Style Loadouts

A loadout lets you apply the styles of one style category with the
keyboard. Once a loadout is set, Alt + 1 through Alt + 8 apply the
first eight styles of that category, in the order they appear in its
Styles menu. For example, with the List loadout set for lists with 2
levels, Alt + 1 applies List 2a and Alt + 2 applies List 2b.

To set a loadout:

1.  Go to Styles \> Configure \> Loadouts and select a category, or use
    its keyboard shortcut:
    - Basic (Ctrl + Shift + B)
    - Captions (Ctrl + Shift + C)
    - Heading (Ctrl + Shift + H)
    - List (Ctrl + Shift + L)
    - Poetry (Ctrl + Shift + P)
    - Plays (Ctrl + Shift + A)
    - Glossary (Ctrl + Shift + G)
    - Exercise (Ctrl + Shift + E)
    - Index (Ctrl + Shift + I)
    - Numeric (Ctrl + Shift + U)
    - Notes (Ctrl + Shift + N)
    - Miscellaneous (Ctrl + Shift + 0)
2.  If the category has styles for different numbers of levels, such as
    List or Poetry, the Style Loadouts window opens and asks "How many
    levels of nesting?" Select the number of levels (or press its
    number key) and select OK.
3.  Place the cursor in the text and press Alt plus the number of the
    style you want to apply.

The loadout stays set until you choose another one, and BrailleBlaster
remembers it the next time you start the program. The name of the
current loadout is shown in the lower right corner of the main window.

#### Using Style Options

Sometimes it is necessary for a braille document to have additional
style rules on certain parts of the text. Style Options allows you to
add various style rules to the text.

##### Setting Your Own Margin

There are times when you have text that does not conform to
BrailleBlaster’s existing style options. There are many oddities when
formatting braille and they cannot all be covered by a predetermined
style. For these situations, you can use Set Cell Position, which allows
you to set the indentation for the line of text at the cursor’s
position.

To set your own margin:

1.  Place your cursor before the element you wish to indent.
2.  Go to Edit \> Set Cell Position, which causes a textbox to open.
3.  Type the cell number where you want your text to start into the
    textbox.
4.  Click OK. The text element is pushed over into the cell number you
    entered.

**Note:** If you type in a number lower than the cell the text is
currently on, it drops down to the next line and begins on that cell.
This command does not work if the cursor is at the end of a line. It is
only applied to one line at a time.

##### Keeping Text on the Same Line

Hitting Enter moves the text down to the next line, but it treats it
as a new element, like a new paragraph in Body Text or a new item in a
List. When you do not want a new element, but need text to stay together,
you can insert a Line Break. This inserts a break at the location of the
cursor, dropping all text following the cursor down to the next braille
line.

To keep text on the same line:

1.  Place your cursor where you want your line break to be.
2.  Go to Edit \> Line Break OR use the keyboard shortcut (Shift +
    Enter).
3.  The text moves down to the next line and starts at the appropriate
    runover.

**Note:** The text starts in the runover cell determined by the current
element’s style. For instance, if the style is Body Text (which has 3-1
margins), inserting a line break starts the new line on cell 1.

##### Keeping Text on the Same Page

Don’t Split is the only style option that wraps elements of different
styles. It is used to keep the selected elements together on the same
braille page.

To keep text on the same page:

1.  Highlight the elements that need to be kept together.
2.  Go to Styles \> Options \> Don’t Split and apply the style option.

**Note:** If the selected elements do not fit on a single braille page,
any text longer than one braille page continues on to the next braille
page.

##### Keep With Next

Selecting Keep With Next causes that element to stay with whichever
element follows it.

To keep an element with the next one:

1.  Select the desired element by highlighting it.
2.  Go to Styles \> Options \> Keep With Next and apply the style
    option.

**Note:** If the second element moves to a new braille page because of
changes to formatting, the element that has the Keep With Next style
applied also moves to that braille page.

##### Adding Blank Lines

The style options Lines Before and Lines After allow you to set the
number of blank lines either before or after. Every style that begins on
a new line automatically has a value of 1 for Lines Before and Lines
After. If you want that element to have a blank line before or after it,
set the value as 2. Some styles already have blank lines by default,
such as Centered Headings, which have a value of 2 for Lines Before and
a value of 2 for Lines After. To add an extra blank line before a
Centered Heading, set the Lines Before value as 3.

To add blank lines:

1.  Highlight the desired element(s).
2.  Go to Styles \> Options.
3.  Click on the Lines Before or Lines After style option.
4.  In the window, enter the value (number of lines) in the textbox.

##### Adding Double Lines

The style option Double Spaced allows you to apply double-line spacing
to highlighted text.

To apply double-line spacing:

1.  Highlight the desired elements to select.
2.  Go to Styles \> Options \> Double Spaced and apply the style option.

##### Removing Text from Lines with Page Numbers

The style option Skip Number Lines determines whether the element should
skip lines that contain page numbers.

To remove text from lines with page numbers:

1.  Go to Styles \> Options \> Skip Number Lines.
2.  Choose one of the following options:
    - Top: Prevents the element from appearing on the top line of the
      braille page.
    - Bottom: Prevents the element from appearing on the bottom line of
      the braille page.
    - Both: Causes the element to skip both the top and bottom lines of
      the braille page.
    - None: Removes other Skip Number Line options if they are no longer
      needed.

Once the style has been selected, it is immediately applied.

**Note:** Keep in mind that even if None is selected, when you have a
Running Head or Guide Words, those lines are automatically skipped
because they are applied to those elements.

(creating-facing-pages)=
##### Creating Facing Pages

Page Side is used to set which side of a page certain text needs to be
on within interpoint documents. This is useful when you have graphics or
material that needs to appear on facing pages, such as tables or
question and answer choices. When formatting decisions cause an element
to move, the selected material continues to appear on the type of page
selected. If the page side is not significant, and you just need a blank
page added, see {ref}`Adding Blank Pages <adding-blank-pages>`.

To create facing pages:

1.  Go to Styles \> Options \> Page Side.
2.  There are two options to choose from: left or right.
    - Page Side Left: Applying this to an element causes that element to
      appear only on the left-hand side, which is an even page.
    - Page Side Right: Applying this causes that element to appear only
      on the right-hand side, which is an odd page.
3.  If the text is on the type of page you have selected, it remains on
    that page; but if it is not, it moves to the type of page you
    selected.

(adding-blank-pages)=
##### Adding Blank Pages

The style options New Pages Before and New Pages After are used to
insert a blank braille page before or after the selected element. This
ensures that formatting decisions made before this point in the document
do not remove a blank page that the transcriber deems necessary. If the
blank page is needed in order for material to appear on facing pages,
see {ref}`Creating Facing Pages <creating-facing-pages>`, as that style option ensures your material
stays facing.

To add a blank page:

1.  Highlight the element you want the blank page to go before or after.
2.  Go to Styles \> Options.
3.  Click on the New Pages Before or New Pages After style option.

If you chose New Pages Before, the highlighted element moves to a
new page. You can then press Ctrl + Enter before the element to add a
blank page.  
If you chose New Pages After, the text after the highlighted element
moves to a new page. You can then press Ctrl + Enter after the element
to add a blank page.

### Working with Page Numbers

BrailleBlaster has many tools for numbering braille and print pages
efficiently.

#### Adding Page Numbers

(adding-print-page-numbers)=
##### Adding Print Page Numbers

If Print page numbers have not automatically been added to your
document, you can add them manually by using the Page tool.

To add print pages:

1.  Type the print page number into your document where a print page
    break should occur.
2.  Highlight that number and go to Styles \> Miscellaneous \> Page, use
    the
    ![miscellaneous icon](miscellaneousicon.PNG "miscellaneous icon")
    button on the Styles toolbar, or use the keyboard shortcut (Ctrl + 5).

If the number is in the middle of a braille page, a print page change
indicator appears across the page with the print page number at the
right margin.

##### Adding a Page Change Indicator with No Print Page Number

You may encounter material or sections with no print page numbers. If
the print page breaks are still relevant, you can manually add a blank
page change indicator that has no print page number.

To add a page change indicator:

1.  Place your cursor before the location where you want the page change
    indicator to appear.
2.  Select Insert \> Blank Print Page Indicator.

(adding-braille-page-numbers)=
##### Adding Braille Page Numbers

Braille page numbers are added automatically with BrailleBlaster. You
can also add more braille pages (if needed) by using Page Break.

**Note:** There must be text present after the cursor to use Page Break.

To add braille page numbers:

1.  Place your cursor where you want the Page Break to appear.
2.  Go to Edit \> Page Break OR use the keyboard shortcut (Ctrl +
    Enter).

The break is inserted after the cursor, forcing all text after the
cursor to the next braille page. You can continue to use this feature to
create more braille pages as needed. In the Style view, the label Page
Break appears on the last blank line before each page break you add.

#### Editing Page Numbers

BrailleBlaster makes editing page numbers easy with the Edit Page Number
tool. This tool can be used to change print and braille page numbers as
needed.

To edit a page number:

1.  Put your cursor anywhere on the page that you wish to change.
2.  Go to Edit \> Edit Page Number or right-click and select Edit Page
    Number from the context menu. This action opens the Page Number
    Dialog window.

The Page Number Dialog gives you several options to change both your
print and braille pages.

![page number dialog window; edit page number tab; print page indicator tab](pagenumberdialog.PNG "page number dialog window; edit page number tab; print page indicator tab")

##### Changing Print Page Indicators

**Note:** This option only appears if a Print Page Number is already
present on the page selected.

To change a print page indicator:

1.  In the Page Number Dialog window, go to Edit Page Number tab \>
    Print Page Indicator tab.
2.  Find the “Change Previous Print Page Indicator from \[X\]” section.

![page number dialog window; edit page number tab; print page indicator tab](pagenumberdialog.PNG "page number dialog window; edit page number tab; print page indicator tab")

3.  Change the number in the textbox (which displays the current print page
    number) to the desired number. The page number can be presented in
    Direct or Uncontracted braille. You can also have a print page number
    that is a combination of two print page numbers separated by a hyphen.
    This changes the first page number and all continuation pages.

4.  If you have NOT inserted a hyphen into the Change Previous Print Page
    Indicator textbox, skip steps 5 and 6: select Ok to save your changes or
    Cancel to leave without saving.

5.  If you HAVE inserted a hyphen into the Change Previous Print Page
    Indicator textbox, the Runover Page Numbers options become available.

- Combined: This option causes the print page runovers to appear as
  hyphenated numbers.
- Implied: This option causes the print page runovers to be displayed
  containing only the second print page number.

**Note:** The options for Runover Page Numbers are based on rules for
print page numbers found in [Braille Formats, 2016 Section
1.11](https://www.brailleauthority.org/formats/formats2016.html).

6.  After you have selected the Runover Page Number option that is
    appropriate for your document, select Ok to save your changes or Cancel
    to leave without saving.

##### Changing Print Page Numbers

To change a print page number:

1.  In the Page Number Dialog window, go to Edit Page Number tab \>
    Print Page Number tab.
2.  Find the “Change Print Page Number from \[X\]” section.

![page number dialog window; edit page number tab; print page number tab](pagenumberdialogprintpage.PNG "page number dialog window; edit page number tab; print page number tab")

3.  Enter the appropriate changes into one or both of the textbox fields.
    **Note:** All numbers must be entered in ASCII. There are two textbox
    fields to fill in:

    Continuation Letter: You can use this textbox to change the Continuation
    Letter from what is shown (e.g., b) to whatever letter is needed (e.g.,
    c). All page number runovers that follow automatically update
    accordingly. This is useful if your agency has special requirements for
    numbering blank pages.

    Page Number: Only changes that instance of the print page number,
    without changing the surrounding page numbers.

4.  Select Ok to save your changes or Cancel to leave without saving.

##### Changing Braille Page Numbers

To change braille page numbers:

1.  In the Page Number Dialog window, go to Edit Page Number tab \>
    Braille Page Number tab.
2.  Find the “Change Braille Page Number from \[X\]” section.

![page number dialog window; edit page number tab; braille page number tab](pagenumberdialogbraillepage.PNG "page number dialog window; edit page number tab; braille page number tab")

3.  Enter the appropriate braille page number for the current page.

4.  Choose Yes for that page to have a {ref}`Running Head <setting-a-running-head>`, or No if not.

Sometimes you may need to change the type of braille page number you
want for your document.

To change the type of braille page number:

1.  In the Page Number Dialog window, go to Edit Page Number tab \> Page
    Number Type tab.

![page number dialog window; edit page number tab; page number type tab](pagenumberdialogpagenumbertype.PNG "page number dialog window; edit page number tab; page number type tab")

2.  Select one of three options from the drop-down menu:

    Normal: The braille page number shows the ordinal number.

    T-page: The braille page number starts with the letter “t” for
    transcriber-generated pages.

    P-page: The braille page number starts with the letter “p” for
    preliminary pages.

**Note:** Once you change the braille page type, the braille page
numbers continue to appear as that type until a new braille page number
type is selected.

3.  Select Ok to save your changes or Cancel to leave without saving.

#### Deleting Page Numbers

##### Deleting Print Page Numbers

There are two options for deleting print page numbers. You can delete
the print page indicator or the print page.

To delete a print page indicator:

1.  In the Page Number Dialog window, go to Edit Page Number tab \>
    Print Page Indicator tab.
2.  Select the Delete Indicator button to delete the print page number
    and all continuation indicators with that print page number. The
    pages remain in your document following the page change indicator,
    but without print page numbers. All other print page numbers remain
    the same.
3.  Select Ok to save your changes or Cancel to leave without saving.

![page number dialog window; edit page number tab; print page indicator tab; red arrow pointing at delete indicator button](pagenumberdialogprintpageindicatordelete.PNG "page number dialog window; edit page number tab; print page indicator tab; red arrow pointing at delete indicator button")

To delete a print page:

1.  In the Page Number Dialog window, go to Edit Page Number tab \>
    Print Page Number tab.
2.  Select the Delete Page button to delete the specific print page
    number and continuation letter currently in the textboxes. The print
    page number is removed from the current braille page and is applied
    on the next braille page.

**Example:** If you delete print page c5, the current c5 no longer has a
print page number, and the next page, d5, becomes print page c5.

3.  Select Ok to save your changes or Cancel to leave without saving.

![page number dialog window; edit page number tab; print page number tab; red arrow pointing at delete page button](pagenumberdialogprintpagedelete.PNG "page number dialog window; edit page number tab; print page number tab; red arrow pointing at delete page button")

**Note:** You can also move or remove Print Page Numbers by going to
Settings \> Page Numbers. The default location is the top right for both
Even Print Page Number and Odd Print Page Number, but you can change
each of these depending on what your agency requires. You can move them
to the top left, bottom left, or bottom right of the page, or have none.

![settings window; page numbers tab; even and odd print page numbers indicated with red arrows](settingspagenumbersprint.png "settings window; page numbers tab; even and odd print page numbers indicated with red arrows")

##### Deleting Braille Page Numbers

To delete a Braille page number, first delete the text or blank space on
that page. If you want to move or remove your braille page numbers, go
to Settings \> Page Numbers to choose how you want your Braille page
numbers to appear in your document. The default is the bottom right for
both Even Braille Page Number and Odd Braille Page Number, but for each
type you can move them to the bottom left, top right, or top left of the
page, or have none.

![settings window; page numbers tab; even and odd braille page numbers indicated with red arrows](settingspagenumbersbraille.png "settings window; page numbers tab; even and odd braille page numbers indicated with red arrows")

(viewing-page-number-changes)=
#### Viewing Page Number Changes

Within the Page Number Dialog window, there is a Page Change List tab
that lists all the changes you have made to the print and braille page
numbers. You can delete your changes by checking the checkbox next to
the corresponding change and then clicking the Delete button at the
bottom of the window. You can navigate to the changed pages by clicking
the Go To button to the right of the list item.

![page number dialog window; page change list tab; delete button selected](pagenumberdialogpagechangelist.PNG "page number dialog window; page change list tab; delete button selected")

### Working with Emphasis

There are many forms of Emphasis in braille that allow the text to be
prominent. Also known as font attributes or typeforms, these range from
common forms of print emphasis to those unique to braille. Each type of
emphasis is explained in Section 9 of the Rules of Unified English
Braille, and when to use or ignore font attributes is detailed in
[Braille Formats, 2016, Section 5:
Typeforms](https://www.brailleauthority.org/formats/formats2016.html).

#### Adding Emphasis

In BrailleBlaster, emphasis is applied to text that has already been
created. To add emphasis, use the appropriate keyboard shortcut or
toolbar button, or go to the Emphasis menu:

- If text is selected, the emphasis is added to the selection.
- If no text is selected, the emphasis is added to the word the cursor
  is in. The cursor can be anywhere in the word or just after its last
  letter. If that whole word already has the emphasis, the command
  removes it instead. If the cursor is not in or next to a word, nothing
  happens.

To emphasize more than one word, highlight the text first.

- Bold (Ctrl + B): Adds Bold to a symbol, word, or passage.
- Italics (Ctrl + I): Adds Italics to a symbol, word, or passage.
- Underline (Ctrl + U): Adds an Underline to a symbol, word, or passage.
- Script (Shift + Alt + S): Adds Script indicators to a symbol, word, or
  passage that mimic handwriting in print. The selected text appears
  light pink in the print view.
- Transcriber Note Symbols: Although Transcriber’s Note (TN) indicators
  are not a print typeform, they add a special emphasis for the braille
  reader. TN indicators are added at the beginning and end of the
  selected text. Adding this emphasis across three elements, for
  example, puts an opening TN indicator at the beginning of the first
  element and a closing TN indicator at the end of the last element.
- Transcriber-Defined Typeforms: There are some types of emphasis in
  print with no braille equivalent such as highlighting, colored font,
  or double underlining. Transcriber-Defined Typeforms allow this
  emphasis to be represented with a braille symbol that is defined on
  the Transcriber’s Notes Page of the document. These indicators and how
  to use them are described in Section 9.5 of the Rules of Unified
  English Braille.
  - Transcriber-Defined 1 (Shift + Alt + 1)
  - Transcriber-Defined 2 (Shift + Alt + 2)
  - Transcriber-Defined 3 (Shift + Alt + 3)
  - Transcriber-Defined 4 (Shift + Alt + 4)
  - Transcriber-Defined 5 (Shift + Alt + 5)

#### Removing Emphasis

Emphasis can be removed by highlighting the text that is emphasized and
selecting the same emphasis option that is currently applied to it. To
remove emphasis from one word, place the cursor in the word and select
the same emphasis option, without highlighting anything.
BrailleBlaster also has tools to make the removal of emphasis easier
from larger pieces of text with more than one applied emphasis style.

##### Removing Emphasis from a Selection

This feature removes all emphasis from a highlighted selection. This
works for whatever amount of text is selected: a few words, a few
paragraphs, or several pages of text.

1.  Highlight any amount of text with emphasis you want removed in your
    file.
2.  Go to Emphasis \> Remove Emphasis from Section or use the keyboard
    shortcut (Ctrl + Shift + R)

The highlighted text is no longer emphasized.

##### Removing All Emphasis from Headings

Headings do not usually need to be emphasized in braille. You can
manually remove emphasis for each heading, or use a tool to remove
emphasis from all headings in one action.

**Note:** It is advisable to save your work before using this feature.

Go to Emphasis \> Remove All Emphasis from Headings.

**Note:** You have to add emphasis manually to headings where it should
be kept after using this tool.

##### Removing All Emphasis from List Prefixes

In print documents, the numbers or letters at the beginning of list
items can appear in bold. This Emphasis is usually considered
unnecessary in braille and is typically removed. BrailleBlaster can
search the file and remove the emphasis from numbers and letters at the
beginning of lists.

**Note:** It is advisable to save your work before using this feature.

Go to Emphasis \> Remove All Emphasis from List Prefixes.

**Note:** You have to add emphasis manually to any list prefixes that
require it after using this tool.

##### Removing All Emphasis from Alphabetic Reference Entry Words

Print often adds emphasis to the entries in indexes and glossaries, but
[Braille Formats,
2016](https://www.brailleauthority.org/formats/formats2016.html) says to
ignore such font attributes unless they are needed for distinction, such
as foreign words or book titles. BrailleBlaster allows you to remove the
emphasis from all of the entry words in those sections designated as a
glossary or index in one action.

**Note:** It is advisable to save your work before using this feature.

Go to Emphasis \> Remove Emphasis from Alphabetic Reference Entry Words.

**Note:** You have to add emphasis manually to any entry words that
require it after using this tool.

### Modifying the Braille Translation

BrailleBlaster works with a program called LibLouis to give transcribers
the most accurate translation possible, but sometimes the translation is
inaccurate and needs to be changed. BrailleBlaster has several tools for
correcting braille text in your current document and applying it to
future documents.

**Note:** In UEB, when a word or other unspaced text, such as a web
address, is too long to fit on one braille line, BrailleBlaster divides
it with the line continuation indicator (dot 5) at the end of the line.
Where it can, it divides after a slash or hyphen, or before a period or
@ sign. A long string that fits whole on the next line is moved there
instead. Other braille codes divide long text at the end of the line
without an indicator.

(entering-braille-directly-into-a-document)=
#### Entering Braille Directly into a Document

Six Key Mode allows six key transcription within BrailleBlaster. When
this tool is activated, you can type braille directly into the Print
View by pressing combinations of the keyboard keys FDS and JKL to create
the six dots of a braille cell.

| Letter | Dot Number |
|--------|------------|
| F      | 1          |
| D      | 2          |
| S      | 3          |
| J      | 4          |
| K      | 5          |
| L      | 6          |

**Note:** If you find this feature does not work for you, it is most
likely your keyboard. Not all keyboards allow more than one letter to be
pressed at a time.

To use Six Key Mode:

1.  Go to Tools \> Six Key Mode or use the keyboard shortcut (Alt + X).
2.  Use the keyboard keys FDS and JKL as the six dots of braille to
    enter text into the Print View. The text that is created from six
    key entry is not translated by BrailleBlaster so what appears in the
    Print View also appears in the Braille View.
3.  To exit out of Six Key Mode and return to regular keyboard entry, go
    back to Tools \> Six Key Mode or use the keyboard shortcut (Alt + X)
    again.

Six Key Mode also works in the Table Editor. See
{ref}`Inserting/Creating an Unformatted Table <inserting-creating-an-unformatted-table>`.

#### Changing the Text Translation

Even after you have designated your translation settings, you can change
how part of the text is translated, ranging from a word to multiple
pages. Change Translation offers two translation options for a selection
of text: Uncontracted and Direct.

To change text translation:

1.  Highlight the section of text to change.

2.  Go to Tools \> Change Translation OR use the Change Translation
    toolbar button
    ![change translation icon](changetranslation.jpg "change translation icon")
    OR right-click and Select Change Translation.

3.  Select the appropriate translation for your document:

    - Uncontracted (Ctrl + Shift + T): Presents the selected text in grade 1
      braille, without the use of contractions. The text is highlighted in
      green in the print view.
    - Direct (Ctrl + D): Presents the literal ASCII translation of the
      selected text. The text is highlighted in purple in the print view.

**Note:** Direct translation is sometimes necessary when you need to
force the translation to appear a certain way, but BrailleBlaster does
not allow it otherwise.

(correcting-the-braille-translation)=
#### Correcting the Braille Translation

Correct Braille Translation allows you to submit translation corrections
for the program LibLouis. This ensures quick and easy recognition of
undefined print characters. The most common corrections are for Unicode
characters (e.g., Unicode: U + 25B6 for a black right-pointing
triangle), proper nouns, and non-English words, though you may find a
translation mistake on occasion.  
When you encounter an undefined Unicode character in the translation,
the Unicode image appears in the Print View, while the Unicode name,
enclosed in Transcriber’s Notes, appears in the Braille View.

![correct translation example showing print and braille views](correcttranslation.jpg "correct translation example showing print and braille views")

##### Making a Braille Translation Correction

To make a braille translation correction:

1.  In the Print View, highlight the character or word that is not
    translating correctly.
2.  Go to Tools \> Correct Braille Translation OR use the keyboard
    shortcut (Ctrl + T). In the Correct Translation window the
    highlighted print word is shown in the Print textbox. There is also
    a Braille textbox for entering the correct translation of the
    character or word.

![correct translation window with print and braille example](correcttranslationexample.jpg "correct translation window with print and braille example")

3.  Choose one of three options appropriate to the correction of the text:

Define New Character: Creates a new character.

Correct Character: Corrects an improperly translated character.

Correct Word: Corrects a proper noun or foreign word.

4.  Select your entry method for typing the correct braille: Six Key or
    ASCII.

5.  Type the corrected braille into the Braille textbox.

6.  Select one of two options for saving your translation correction or
    Cancel to leave without making changes:

Save Translation Locally: Allows you to save to a locally designated
file on your computer. This option is for personal translation options.

Save Translation Globally: Saves to a local file on your computer and
submits the correction to APH. APH reviews the change for future
BrailleBlaster releases and to share with others who use LibLouis. This
process of continuous improvement to the translation tables helps
braille readers around the world receive timely, accurate braille.

##### Viewing Past Braille Translation Corrections

To view past braille translation corrections:

1.  Select the View Corrections button at the bottom of the Correct
    Translation window. This action opens another window where your
    corrections to translations can be viewed.

![corrected translations window](correcttranslationviewcorrections.PNG "corrected translations window")

2.  Select the Edit Translation button to make edits to translations you
    have previously entered OR select a translation from the list and click
    the Delete Entry button to delete translations that are no longer
    needed.

3.  Select Cancel to return to the Correct Braille Translation window
    without making any changes.

(finding-and-replacing-text-and-styles)=
### Finding and Replacing Text and Styles

The Find and Replace tool allows you to find and edit text and
formatting easily.

To open Find and Replace, go to Edit \> Find... OR use the keyboard
shortcut (Ctrl + F). The Find and Replace window has these parts:

- Find: The textbox where you type the text you want to find, and a
  Formatting button for finding formatted text. The box under it lists
  any Find formatting you have chosen.
- Replace With: The textbox where you type the replacement text, and a
  Formatting button for changing formatting. The box under it lists any
  Replace formatting you have chosen.
- Direction: Down searches toward the end of the document and Up
  searches toward the beginning. Down is selected unless you change it.
- Match Case and Whole Word checkboxes.
- Find Next, Replace, and Replace All buttons.
- Reset and Close buttons.

The Find and Replace With textboxes remember what you have typed in
them. Select the arrow at the right side of either textbox to choose
something you searched for earlier. When you open Find and Replace
again, it shows your last search, including any formatting you chose.

**Note:** A non-breaking space appears as a black square (■) in the
Find and Replace With textboxes.

#### Finding Text

To find text in your document:

1.  Go to Edit \> Find... OR use the keyboard shortcut (Ctrl + F).

2.  Type the text you want to search for into the Find textbox.

    BrailleBlaster searches for exactly the characters you type,
    including punctuation and symbols such as \$, ?, \*, and
    parentheses. Any number of spaces in the Find textbox matches any
    number of spaces in the document, and a straight apostrophe (') finds
    a curly apostrophe (’) and the other way around. BrailleBlaster also
    finds text that is only partly bold, italic, or in another text
    attribute.

![Find and Replace window with "the" in the Find textbox and Whole Word checked](find.png "Find and Replace window with \"the\" in the Find textbox and Whole Word checked")

3.  (Optional step) Select one or both options to narrow down the search:

    - Match Case: Only finds the text with the same capitalization as you
      typed it.  
      **Example:** If you search for “THE” with Match Case checked,
      BrailleBlaster only finds instances of the fully capitalized
      characters “THE” and ignores any others, like “The” or “the.”

    - Whole Word: Only finds the text when it is not part of a longer
      word. A match cannot have a letter or number directly before or
      after it, but it can have a space or punctuation.  
      **Example:** If you search for “the” with Whole Word checked,
      BrailleBlaster finds “the” where it stands alone as a word, even
      in “the,” or “(the”, and ignores results like “theater,” “them,”
      “bathe,” and so on.

4.  (Optional step) Under Direction, select Down to search toward the
    end of the document or Up to search toward the beginning.

5.  Select the Find Next button. BrailleBlaster searches from the
    cursor in the direction you chose and highlights the next instance of
    the text in the Print View.

6.  (Optional step) Continue selecting Find Next to move through the
    document.

    When BrailleBlaster reaches the end of the document (or the
    beginning, if you are searching Up), it tells you so. Select OK to
    continue searching from the other end of the document, or Close to
    stop. If you search Down from the beginning of the document and the
    text is not there, BrailleBlaster shows Word Not Found.

7.  Select Close when finished.

**Note:** Find does not find text that runs across two paragraphs or
other blocks of text.

#### Replacing Text

To replace text in your document:

1.  Go to Edit \> Find... OR use the keyboard shortcut (Ctrl + F).

2.  Type the text you want to replace into the Find textbox.

3.  (Optional step) If appropriate, check the Match Case or Whole Word
    checkboxes, and choose a Direction.

    - Match Case: Only finds the text with the same capitalization as you
      typed it.  
      **Example:** If you enter “even” in the Find textbox with Match Case
      checked, BrailleBlaster finds “even” but skips “Even” and “EVEN.”
    - Whole Word: Only finds the text when it is not part of a longer
      word.  
      **Example:** If you search for “the” with Whole Word checked,
      BrailleBlaster only finds instances of “the” where it stands alone as
      a word, and ignores results like “theater,” “them,” “bathe,” and so
      on.

4.  Type the replacement text in the Replace With textbox.

    To delete the text instead, leave the Replace With textbox empty.

![Find and Replace window with "even" in the Find textbox, "odd" in the Replace With textbox, and Match Case checked](findreplace.png "Find and Replace window with \"even\" in the Find textbox, \"odd\" in the Replace With textbox, and Match Case checked")

5.  Select Find Next to highlight the first instance of the text.

6.  Select Replace to replace the highlighted instance.
    BrailleBlaster then highlights the next instance in the direction you
    chose, so you can select Replace again to replace it or Find Next to
    skip it.

    If no instance is highlighted when you select Replace, BrailleBlaster
    highlights the next instance first without changing it. Select
    Replace again to replace it.

7.  (Optional step) Select Replace All to replace every instance of the
    text in the document at once, without stepping through them.
    BrailleBlaster then tells you how many instances it replaced.

8.  Select Close when you are finished.

Replace and Replace All give the same result. How the capitalization of
the replacement text is set depends on Match Case:

- Match Case checked: The replacement text goes into the document
  exactly as you typed it.
- Match Case unchecked: The replacement text follows the capitalization
  of the text it replaces.
  - If the found text is all capital letters, the replacement text is
    changed to all capital letters.
  - If the found text starts with a capital letter, the replacement text
    is changed to start with a capital letter.
  - Otherwise, the replacement text goes in as you typed it.

  Capital letters that you type in the Replace With textbox are never
  changed to lowercase.

  **Example:** With Match Case unchecked, if you find “even” and
  replace it with “odd,” “even” becomes “odd,” “Even” becomes “Odd,”
  and “EVEN” becomes “ODD.”

When the found text is partly bold, italic, or in another text
attribute, the replacement text goes where the found text starts, and
the text around it keeps its formatting.

**Note:** Replace and Replace All do not change text in tables. Replace
shows a message when the highlighted text is in a table, and Replace
All tells you how many instances it found in tables. Use the Table
Editor to change text in a table.

**Note:** To undo a Replace All, use Edit \> Undo (Ctrl + Z) once. Each
Replace is undone one at a time.

#### Finding Formatted Text

In addition to changing text through the Find and Replace function, the
formatting on text can also be located using the Formatting button
beside the Find textbox.

To find formatted text:

1.  Go to Edit \> Find... OR use the keyboard shortcut (Ctrl + F).
2.  Select the Formatting button beside the Find textbox. The Find
    Formatting choices open below it, and the button changes to Close
    Formatting.

The three types of formatting that can be searched for are:

- Styles: Focuses on Styles of text and margins.
- Text Attributes: Focuses on Emphasis and Translation of text.
- Containers: Focuses on other boxes of text such as a box or full color
  box.

![Find and Replace window with the Formatting choices open for both Find and Replace With](findformat.png "Find and Replace window with the Formatting choices open for both Find and Replace With")

Each type has a Not checkbox, a list, and an Add button.

- Add: Only finds the text you typed if it has the selected
  formatting.  
  **Example:** If you type “The” in the Find textbox and add “Heading 1”
  to the Find box, your search only finds the word “The” if it appears
  within a Heading 1 style and ignores all other instances.

- Not checkbox: Finds all instances of the text unless they have the
  selected formatting.  
  **Example:** If you type “The” in the Find textbox, check Not, and add
  “Heading 1,” the Find box shows “Not Heading 1,” and your search finds
  all instances of “The” that are not within Heading 1 styles.

![Find and Replace window with Heading 1 added under Find](findheading1.png "Find and Replace window with Heading 1 added under Find")

![Find and Replace window with Not Heading 1 added under Find](findnotheading1.png "Find and Replace window with Not Heading 1 added under Find")

3.  Styles, Text Attributes, and Containers each have lists of options.
    Select whatever Formatting is appropriate.

4.  Select Add to add the Style, Text Attribute, or Container to the
    box under the Find textbox.

    You can add more than one item. BrailleBlaster then only finds text
    that matches all of them. If you decide you do not want an item
    included in your Formatting, select Reset to clear it (Reset also
    clears the rest of the search; see Resetting Find and Replace).

5.  Select Close Formatting to hide the Find Formatting choices. The
    Formatting you have selected stays listed under the Find textbox.

6.  Select Find Next to find the formatted text.

7.  When finished, select Close to exit the Find and Replace window.

You can leave the Find textbox empty to search for formatting alone.
Each stretch of text with that formatting is then one match.

**Example:** With the Find textbox empty and “Bold” added to the Find
box, Find Next highlights each piece of bold text in turn.

#### Replacing Formatted Text

To replace formatted text:

1.  Go to Edit \> Find... OR use the keyboard shortcut (Ctrl + F).

2.  Type the text you want to change into the Find textbox, or add Find
    formatting as described in Finding Formatted Text.

3.  Select the Formatting button beside the Replace With textbox. The
    Replace Formatting choices open below it.  
    The two types of formatting that can be changed are:

    - Styles: Focuses on Styles of text and margins.
    - Text Attributes: Focuses on Emphasis and Translation of text.

    Both have an Add button. Only Text Attributes has the Remove
    checkbox.

    - Add: Adds the selected format to the text BrailleBlaster finds.  
      **Example:** If you type “even” in the Find textbox and add “Bold”
      to the Replace box, each “even” becomes bold.
    - Styles apply to the whole paragraph or block of text that contains
      the found text.  
      **Example:** If you type “The” in the Find textbox and add
      “Heading 1” to the Replace box, each paragraph that contains “The”
      changes to the Heading 1 style.
    - Remove: Check Remove before selecting Add to take the selected
      Text Attribute off the found text. You cannot remove a style, but
      you can replace it. Indicate the style you are looking for in Find
      and the style you are replacing it with in Replace.

![Find and Replace window with "even" in the Find textbox and Bold added under Replace With](replaceformat.png "Find and Replace window with \"even\" in the Find textbox and Bold added under Replace With")

4.  Styles and Text Attributes have lists of options. Select whatever
    Formatting is appropriate.

5.  Select the Add button to add the Style or Text Attribute to the box
    under the Replace With textbox.

    **Note:** You can add only one style under Replace With. To choose a
    different style, select Reset and start again.

6.  Choose what happens to the text:

    - To change only the formatting, leave the Replace With textbox
      empty. The found text stays as it is.
    - To change the text too, type the new text in the Replace With
      textbox. Text Attributes are added to the new text only, not to
      the text around it.

7.  Select Close Formatting to hide the Replace Formatting choices.
    The Formatting you have selected stays listed under the Replace With
    textbox.

8.  Select Find Next and then Replace, or select Replace All, as
    described in Replacing Text.

9.  When finished, select Close to exit the Find and Replace window.

**Note:** If you search for formatting only (the Find textbox is empty),
you must type Replace With text or add Replace formatting. Otherwise
BrailleBlaster shows “Choose Replace With text or formatting!” and does
not change anything. If you type Replace With text, each stretch of text
with the Find formatting is replaced with it.

#### Resetting Find and Replace

Select Reset to start a new search. Reset clears the Find and Replace
With textboxes and all selected formatting, unchecks Match Case and
Whole Word, and sets Direction back to Down. Your earlier searches are
still listed in the Find and Replace With textboxes.

#### Repeating the Last Search

You can repeat your last search even after closing Find and Replace:

- F3: Finds the next instance of your last search, toward the end of
  the document.
- Shift + F3: Finds the previous instance of your last search, toward
  the beginning of the document.

Both keys search from the cursor and highlight the text in the Print
View. They work with the Find and Replace window open or closed. They
repeat the last search that found something, including its Match Case,
Whole Word, and formatting choices. They only find text; they never
replace it.

(working-with-links-and-bookmarks)=
### Working with Links and Bookmarks

A link connects text in your document to a web address, an email
address, a file, or a place in the same document. A bookmark marks a
place in the document so that a link can point to it.

(inserting-a-link)=
#### Inserting a Link

The Insert Link command only works when text is selected or the cursor
is already in a link. If no text is selected and the cursor is not in a
link, nothing happens.

To link text to a web address, email address, or file:

1.  Highlight the text you want to turn into a link. The text must be
    in one paragraph and have the same emphasis throughout.

2.  Go to Insert \> Insert Link OR use the keyboard shortcut (Ctrl + K).
    You can also right-click and select Insert Link from the context
    menu. This action opens the Insert Link window.

3.  On the External Links tab, type the address in the textbox.

4.  Press Enter or select the Insert Link button to add the link. Select
    Cancel or press Escape to close the window without making any
    changes.

To link text to a bookmark in the same document:

1.  Add a bookmark where you want the link to go. See
    {ref}`Adding and Using Bookmarks <adding-and-using-bookmarks>`.

2.  Highlight the text you want to turn into a link.

3.  Go to Insert \> Insert Link OR use the keyboard shortcut (Ctrl + K).

4.  Select the Internal Links tab. It lists every bookmark in the
    document.

5.  Select a bookmark from the list, then press Enter or select the Set
    Internal Link button.

In the Print view, links appear as blue underlined text. When the cursor
is in a link, the status bar at the bottom of the window shows the
address of the link.

#### Editing, Removing, and Following Links

To change or remove a link:

1.  Place the cursor in the link.

2.  Go to Insert \> Insert Link OR use the keyboard shortcut (Ctrl + K).
    The Insert Link window opens on the tab for that kind of link. For
    an external link, the textbox shows its current address.

3.  To change the link, type a new address on the External Links tab
    and select Insert Link, or choose a different bookmark on the
    Internal Links tab and select Set Internal Link.

4.  To remove the link, select Remove Link on the External Links tab or
    Remove Internal Link on the Internal Links tab. The text stays in the
    document; only the link is removed.

To follow a link, hold down Ctrl and click the link (Ctrl + Click). An
external link opens in your web browser or in the program your computer
uses for that address. An internal link moves the cursor to its
bookmark.

(adding-and-using-bookmarks)=
#### Adding and Using Bookmarks

A bookmark is a name you give to a paragraph or other element in the
document. Internal links point to bookmarks. To manage bookmarks, go to
Navigate \> Bookmarks OR use the keyboard shortcut (Ctrl + Shift + K).
You can also right-click and select Bookmarks from the context menu.

The Bookmarks window has a textbox for a new bookmark name, a list of
every bookmark in the document, and these buttons:

- Add Bookmark at Cursor: Adds a bookmark with the name in the textbox
  to the element the cursor is in.
- Remove Selected Bookmark: Removes the bookmark selected in the list.
- Go To Selected Bookmark: Moves the cursor to the bookmark selected in
  the list.
- Clear Selection: Clears the selection in the list.

To add a bookmark:

1.  Place the cursor in the paragraph you want to bookmark.

2.  Go to Navigate \> Bookmarks OR use the keyboard shortcut (Ctrl +
    Shift + K).

3.  Type a name for the bookmark in the textbox. Each bookmark must have
    a different name. If the textbox is empty or the name is already
    used, no bookmark is added.

4.  Press Enter or select Add Bookmark at Cursor.

To go to a bookmark, open the Bookmarks window, then double-click the
bookmark in the list, or select it and press Enter or select Go To
Selected Bookmark.

When the cursor is in an element that has a bookmark, the status bar
shows Bookmark ID: followed by the bookmark name.

**Note:** Removing a bookmark does not remove links that point to it.
Those links no longer go anywhere until you change or remove them.

(operations-specific-to-nimas-files)=
### Operations Specific to NIMAS Files

Since BrailleBlaster is intended to work hand in hand with XML and NIMAS
files, there are some tools in BrailleBlaster that are designed to work
with this file type only.

#### Using Publisher’s Production Notes

The Production Note Manager is a tool that was designed to manage
production notes. Production notes are added by the publisher and are
meant to assist with the physical production of the textbook. There are
many different kinds of production notes and some are useful in the
braille transcription process, while others are not. The Production Note
Manager lets you view these notes and decide which notes you would like
to Keep, Hide, or Remove.

To keep, hide, or remove production notes:

1.  Go to Tools \> Production Note Manager.
2.  A window opens listing the publisher’s notes. Choose one of three
    options:

![production note manager window](productionnotemanager.PNG "production note manager window")

- Keep: While production notes are not usually found in the actual print
  book, there is a chance that the text has been improperly labeled or
  is a useful picture description. Select the Keep option to keep the
  production note in the braille.
- Hide: Selected as the default for all production notes, Hide removes
  them from the braille translation but keeps them in the file so they
  can be referenced in future versions that might not be meant for
  braille.
- Remove: Removes production notes entirely by deleting them from the
  file. This is not recommended as they are not recoverable after this
  action is taken.

**Note:** You can also choose options that affect all production notes,
depending on what you need in your file: Keep All, Hide All, or Remove
All.

3.  Click Apply to save your choice OR Cancel to leave the window.

(navigating-a-nimas-file)=
#### Navigating a NIMAS File

The Book Tree allows navigation through NIMAS files via a list of nested
headings. It shows the defined section levels listed in the NIMAS file.

![book tree window](booktree.jpg "book tree window")

To navigate using the Book Tree:

1.  Go to Navigate \> Book Tree or use the keyboard shortcut (Alt + End).
2.  To display and navigate through ALL of the levels in ALL of the
    sections, select the right-facing arrow to the left of the file
    name.
3.  Select the section you want to navigate to and choose the Navigate
    button at the bottom of the window.
4.  Select Close to cancel the navigation action.

## Glossary

**ASCII:** Stands for the American Standard Code for Information
Interchange, but it is simplest to think of it as the print symbols that
can be created by a keyboard.

**Book Tree:** The Book Tree is similar to a table of contents, showing
the hierarchy of the book’s material. Although it does not show you the
page numbers, selecting a section takes you to that page in the file.
NIMAS files can be navigated using the Book Tree, which shows the
Section tags and headings applied by the publisher.

**Bookmarks** (Ctrl + Shift + K): Opens the Bookmarks window from
Navigate \> Bookmarks, where you can add, remove, and go to bookmarks.
A bookmark names a place in the document so that an internal link can
point to it. See
{ref}`Adding and Using Bookmarks <adding-and-using-bookmarks>` for more
information.

**Breadcrumb:** The breadcrumbs feature shows different levels of styles
applied to a piece of text. They are visible in the bottom section of
the toolbar and show any containers and section tags. Clicking on one of
the levels shown within the breadcrumbs highlights the section of text
it applies to in the print view.  
**Note:** When using a screen reader while breadcrumbs is active, any
change to the breadcrumbs is read. You can turn breadcrumbs off by going
to View \> Toggle Views \> Breadcrumbs.

**Close** (Ctrl + W): Closes the current document, but BrailleBlaster
(and any other documents) remains open. Clicking the X in the tab above
the print view where the file name appears (or New Document if you
have not saved it with a new name yet) has the same result—closing only
that document.

**Container:** BrailleBlaster automatically views some styles as being
kept in a container, including List, Poetry, and Boxes. The word
CONTAINER appears before the style name in the breadcrumbs, and when
clicked, selects all of the elements with that particular style
contained in the container. Once selected, you can select {ref}`Unwrap Element <removing-a-style>` from the tools menu to remove that style
from the highlighted text, returning it to body text (3-1 margins). You
can also search for particular containers in {ref}`Find and Replace <finding-and-replacing-text-and-styles>`.

**Contraction Relaxer:** A group on the Translation Settings tab that
adds UEB contractions to uncontracted UEB one unit at a time. See
{ref}`Allowing Some Contractions in Uncontracted UEB <contraction-relaxer>`.

**Element:** Each section of text with a style applied to it is
considered an element in BrailleBlaster. For example, every individual
paragraph of Body Text or every individual line of a Poem is considered
an element. You can navigate through each element, as described in
{ref}`Navigating Through Text Elements <navigating-through-text-elements>`,
to review the formatting.

**Exit** (Alt + F4): Closes the BrailleBlaster application, including
any open documents but giving an opportunity to save if changes have
been made.

**Image Placeholder:** A set of blank lines that leaves room for a
tactile graphic. Each image placeholder has a number of lines, an image
file, and alt text. Insert and edit image placeholders with Insert \>
Image Manager. See
{ref}`Creating Blank Space for a Tactile Graphic <creating-blank-space-for-a-tactile-graphic>`
for more information.

**Insert Link** (Ctrl + K): Opens the Insert Link window from Insert \>
Insert Link, where you can link the selected text to a web address,
email address, file, or bookmark, or change or remove the link the
cursor is in. Nothing happens if no text is selected and the cursor is
not in a link. See {ref}`Inserting a Link <inserting-a-link>` for more
information.

**Loadouts:** Loadouts allow you to create shortcut keys for styles.
There are not enough shortcut key combinations available for every style
in BrailleBlaster. As an alternative, you can configure the loadout to a
particular style type and designate the style levels (as appropriate) to
quickly change the formatting of your text, using shortcut keys rather
than clicking with the mouse. See
{ref}`Configuring Style Loadouts <configuring-style-loadouts>` for more information.

**Set Cell Position:** Sets the indentation position of the text at your
chosen cursor position. A dialog box opens in which you can type the
cell number where the text at the cursor should start. If you type in a
number lower than the cell the text is currently on, it moves to the
next line and begins in that cell. It does not work if the cursor is at
the end of a line.

**Styles:** Styles impact the margins of the braille and the use of
blank lines in your document. BrailleBlaster uses many different
“styles” to convey to the braille reader how the print is formatted. The
default layout of BrailleBlaster shows the style view on the left, so
that the name of the style is in line with the corresponding print to
the right. The complete detailed list of styles are found in the
{ref}`Appendix A: Formatting Styles <appendix-a-formatting-styles>`.  
**Note**: An asterisk next to a style name in the Style view represents
an image in that element.

**Toggle:** Turns something on or off. For example, clicking View \> Toggle
Views \> Breadcrumbs turns off the Breadcrumbs, removing them from the
toolbar. Clicking View \> Toggle Views \> Breadcrumbs a second time
turns them on, putting them back on the toolbar.

## Help

As with any software program, you may run across some
problems in BrailleBlaster from time to time. There are many tools in
the program for reporting these errors as well as instructions on how to
use the program more effectively.

### Using the Help Menu

The Help menu in BrailleBlaster covers several areas. Some things you
can use Help for include:

- Open this user guide with Help \> BrailleBlaster User Guide or the
  keyboard shortcut (F1). The guide opens in your web browser from a
  copy installed with BrailleBlaster, so it works without an internet
  connection. The latest version is online at
  <https://aphtech.github.io/brailleblaster-docs/>.
- Check for Updates, for the most up-to-date version of the program.
- Find which version of BrailleBlaster you are using, which is helpful
  for reporting errors to APH staff. Help \> About BrailleBlaster shows
  the versions of BrailleBlaster, LibLouis, Pandoc, and Java, and the
  name and version of your operating system.
- Open the BrailleBlaster website to find additional information.
- Report errors with View Log or Reset BB.

### Reporting BrailleBlaster Issues

Sometimes, BrailleBlaster has exceptions that appear when specific
strings of actions are performed that the program cannot render,
resulting in an error. If an exception occurs, the most effective way to
solve it is to revert to your most recent save and try making the
changes again.

One of the most important things to do if an exception happens is to
report it with the Exception Reporting Service. Please help improve
BrailleBlaster for other users by taking advantage of this feature. When
an exception pop-up appears, send the exception to APH with the Send Report
button, or click Don’t Send Report to close the exception. We encourage
you to report these exceptions rather than dismiss them so
BrailleBlaster continues to improve.

View Log and Reset BB are both tools that can be found in the Help menu
to report other potential BrailleBlaster errors. View Log provides the
ability to view or save a software error log in the event that
BrailleBlaster encounters an unexpected problem. This log can be
provided to the technical support staff at APH to assist them in
troubleshooting.  
Reset BB is included because of potential conflicts
that can occur when updating the program. If documents do not open after
updating, but the previous version of BrailleBlaster worked fine, it is
likely caused by one of these conflicts.

**CAUTION:** The Reset BB feature deletes all user data, which includes
changes to the translation, page settings, and font size. It is not
recommended to use this feature unless first instructed to do so by an
APH employee.

(appendix-a-formatting-styles)=
## Appendix A: Formatting Styles

Style menu items are found both in the Styles menu and as buttons on the
toolbar.

![styles drop-down menu](BBstylesdropdown.jpg "styles drop-down menu")

![styles toolbar](styletabontoolbar.jpg "styles toolbar")

There are many Style options BrailleBlaster supports that are accessed
from the buttons on the toolbar or from the Styles menu. Refer to
[Braille Formats,
2016](https://www.brailleauthority.org/formats/formats2016.html) for
further instruction on when to use each style.

Margins are presented as a hyphenated number with the indent listed
first and the runover second. For example, a list item (which is in 1-3)
has an indent of 1 and a runover of 3. In other words, the first symbol
of the element with this style appears in cell 1, and if a second line
is needed, that line and all subsequent lines begin in cell 3.

### Basic Styles

These styles include some of the simple styles common to transcription.

![basic styles menu](stylesbasicmenu.jpg "basic styles menu")

#### Basic Styles Specification Table

| Style Name | Description | Margins | Blank Line |
|----|----|----|----|
| Blocked Text | Left justified paragraph | 1-1 | Before |
| Body Text | Indented paragraph (default) | 3-1 | None |
| Centered Text | Text centered on the page | Variable | None |
| Displayed 3-5 | Multiple displayed sentences following blocked text (1-1) or body text (3-1) | 3-5 | Before & After |
| Displayed Blocked Text | Displayed blocked paragraph following blocked text (1-1) | 3-3 | Before & After |
| Displayed Body Text | Displayed indented paragraph following body text (3-1) | 5-3 | Before & After |

(numeric-styles)=
### Numeric Styles

Numeric styles apply the margins selected based on the indentation of the
first cell of text and the runover position used with no additional
formatting. They are arranged in submenus based on the indentation,
ranging from 1 to 11.

![numeric styles menu](stylesnumericmenu.jpg "numeric styles menu")

#### Numeric Styles Specification Table

| Style Name | Description | Margins | Blank Line |
|----|----|----|----|
| 1-1 | Text begins in cell 1 with runovers in cell 1 | 1-1 | None |
| 1-3 | Text begins in cell 1 with runovers in cell 3 | 1-3 | None |
| … | … | … | … |
| 11-9 | Text begins in cell 11 with runovers in cell 9 | 11-9 | None |
| 11-11 | Text begins in cell 11 with runovers in cell 11 | 11-11 | None |

### Heading Styles

These styles follow the hierarchy of headings according to [Braille
Formats,
2016](https://www.brailleauthority.org/formats/formats2016.html). For
details on inserting a Running Head, see {ref}`Setting a Running Head <setting-a-running-head>`.

![heading styles menu](headingbuttondropdown.jpg "heading styles menu")

#### Heading Styles Specification Table

| Style Name | Description | Margins | Blank Line |
|----|----|----|----|
| Heading 1 | Main heading (Centered Heading - First Level) | Variable | Before & After |
| Heading 2 | Subheading (Cell 5 Heading - Second Level) | 5-5 | Before |
| Heading 3 | Subheading (Cell 7 Heading - Third Level) | 7-7 | Before unless immediately following a Heading 2 |

### List Styles

List styles are arranged in submenus based on the number of levels
within the list, ranging from 1 to 5. Each style begins with the word
List followed by the number for each level within the list. After the
number there is a letter indicating the separate margins in each level.
BrailleBlaster automatically moves entries within a list to immediately
follow one another, and includes a blank line before the first list entry and
after the last entry.

![list styles menu](listbuttondropdown.jpg "list styles menu")

#### List Styles Specification Table

| Style Name | Description | Margins | Blank Line |
|----|----|----|----|
| List 1 | List with 1 level | 1-3 | Before & After all 1 level list entries |
| List 2a | First level in a list with 2 levels | 1-5 | Before & After all 2 level list entries |
| List 2b | Second level in a list with 2 levels | 3-5 | Before & After all 2 level list entries |
| … | … | … | … |
| List 5d | Fourth level in a list with 5 levels | 7-11 | Before & After all 5 level list entries |
| List 5e | Fifth level in a list with 5 levels | 9-11 | Before & After all 5 level list entries |

### Exercise Material Styles

Exercise styles are arranged in submenus based on the number of levels
within the exercise, ranging from 1 to 5. Each style begins with the
word Exercise followed by the number for each level within the exercise.
After the number there is a letter indicating the separate margins in
each level. For example, an exercise that is only an open-ended question
has one level, while a question with answer choices has two levels. See
[Braille Formats, 2016 Section
10](https://www.brailleauthority.org/formats/formats2016.html) for more
information.

![exercise material styles menu](styleexercisemenu.jpg "exercise material styles menu")

#### Exercise Material Styles Specification Table

| Style Name     | Description                               | Margins | Blank Line |
|----------------|-------------------------------------------|---------|------------|
| Directions     | First paragraph of unnumbered directions  | 5-5     | None       |
| Directions 7-5 | Second paragraph of unnumbered directions | 7-5     | None       |
| Exercise 1     | Exercise with 1 level                     | 1-3     | None       |
| Exercise 2a    | First level in an exercise with 2 levels  | 1-5     | None       |
| Exercise 2b    | Second level in an exercise with 2 levels | 3-5     | None       |
| …              | …                                         | …       | …          |
| Exercise 5d    | Fourth level in an exercise with 5 levels | 7-11    | None       |
| Exercise 5e    | Fifth level in an exercise with 5 levels  | 9-11    | None       |

### Poetry Styles

Poetry styles are arranged in submenus based on the number of levels
within the poem, ranging from 1 to 5. Each style begins with the word
Poetry followed by the number for each level within the poem. After the
number there is a letter indicating the separate margins in each level.
For information about line numbered poetry, see {ref}`Line Numbering <line-numbering>`.

![poetry styles menu](stylepoetrymenu.jpg "poetry styles menu")

#### Poetry Styles Specification Table

| Style Name | Description                          | Margins | Blank Line |
|------------|--------------------------------------|---------|------------|
| Poetry 1   | Poem with 1 level                    | 1-3     | None       |
| Poetry 2a  | First level in a poem with 2 levels  | 1-5     | None       |
| Poetry 2b  | Second level in a poem with 2 levels | 3-5     | None       |
| …          | …                                    | …       | …          |
| Poetry 5d  | Fourth level in a poem with 5 levels | 7-11    | None       |
| Poetry 5e  | Fifth level in a poem with 5 levels  | 9-11    | None       |

### Caption Styles

The Caption style is for captions that are part of the print book. It
does not add transcriber’s notes indicators, so add them to captions
yourself when appropriate.

The Description style is for descriptions written by the transcriber.
BrailleBlaster automatically adds transcriber’s notes indicators to
text in the Description style. For this reason, highlight the entire
description before applying the style so that the TN symbols are
placed in the correct location.

![caption styles menu](stylescaptionsmenu.jpg "caption styles menu")

#### Caption Styles Specification Table

| Style Name | Description | Margins | Blank Line |
|----|----|----|----|
| Caption | Print provided caption for illustrative materials | 7-5 | None |
| Description | Transcriber generated description for illustrative materials | 7-5 | None |

### Glossary Styles

Glossary styles are arranged in submenus based on the number of levels
within the glossary, ranging from 1 to 5. Each style begins with the
word Glossary followed by the number for each level within the glossary.
After the number there is a letter indicating the separate margins in
each level. Typically, the publisher has identified the term and the
definition within the file, allowing the term to be used as a Guide Word
automatically.

![glossary styles menu](styleglossarymenu.jpg "glossary styles menu")

#### Glossary Styles Specification Table

| Style Name  | Description                              | Margins | Blank Line |
|-------------|------------------------------------------|---------|------------|
| Glossary 1  | Glossary with 1 level                    | 1-3     | None       |
| Glossary 2a | First level in a glossary with 2 levels  | 1-5     | None       |
| Glossary 2b | Second level in a glossary with 2 levels | 3-5     | None       |
| …           | …                                        | …       | …          |
| Glossary 5d | Fourth level in a glossary with 5 levels | 7-11    | None       |
| Glossary 5e | Fifth level in a glossary with 5 levels  | 9-11    | None       |

### Index Styles

Index styles are arranged in submenus based on the number of levels
within the index, ranging from 1 to 5. Each style begins with the word
Index followed by the number for each level within the index. After the
number there is a letter indicating the separate margins in each level.

![index styles menu](styleindexmenu.jpg "index styles menu")

#### Index Styles Specification Table

| Style Name | Description                            | Margins | Blank Line |
|------------|----------------------------------------|---------|------------|
| Index 1    | Index with 1 level                     | 1-3     | None       |
| Index 2a   | First level in an index with 2 levels  | 1-5     | None       |
| Index 2b   | Second level in an index with 2 levels | 3-5     | None       |
| …          | …                                      | …       | …          |
| Index 5d   | Fourth level in an index with 5 levels | 7-11    | None       |
| Index 5e   | Fifth level in an index with 5 levels  | 9-11    | None       |

### Note Styles

The styles for notes include those for footnotes (Braille Formats, 2016 Section 16),
but this style can also be used for endnotes and notes to a simple
table, as they have the same margins. If a footnote has multiple
paragraphs, the second paragraph needs to be formatted separately in
5-3. If the note is for a table which is presented in a listed, linear,
or stairstep format, do not use the Footnote style (1-3) as these should
have 7-5 margins. Designating text as a footnote only adjusts the
margins; it does not insert the note separation line or move the text to
the bottom of the print page.

To insert the Note Separation line:

1.  The Note Separation Line appears after the text element where your
    cursor is placed, meaning you must place your cursor at the end of
    the text previous to the footnote. If your cursor is at the
    beginning of the footnote, the Note Separation Line appears after
    the footnote.
2.  Go to Insert \> Note Separation Line.
3.  The Note Separation Line appears in the print view as the ASCII
    characters `"333333` (a quotation mark followed by six 3s). It is
    inserted as Direct translation, so it is highlighted the same way as
    other Direct text.

Incidental notes, with and without a heading, can also be used for cross
references as they have the same margins (Braille Formats, 2016 Section 9.6).

**Incidental Note without a Heading** can also be used for footnotes to
a listed, linear, or stairstep table, and for speaker’s notes in a slide
presentation. If the Incidental note has a heading, it needs to be
designated separately as a Cell 7 Heading.

![note styles menu](stylenotesmenu.jpg "note styles menu")

#### Note Styles Specification Table

| Style Name | Description | Margins | Blank Line |
|----|----|----|----|
| Incidental Note with Heading | Incidental note or cross-reference with a heading | 5-5 | Before & After |
| Incidental Note without a Heading | Incidental note or cross-reference without a heading | 7-5 | Before & After |
| Footnote | Footnote that appears at the bottom of the print page, footnote to a table, or endnote | 1-3 | None |

### Play Styles

Plays are formatted according to their type. There are two types of
plays: Prose and Verse. A prose play is written in paragraph format,
while Verse appears like poetry in print (Braille Formats, 2016 Section 13).

![play styles menu](styleplaysmenu.jpg "play styles menu")

#### Play Styles Specification Table

| Style Name | Description | Margins | Blank Line |
|----|----|----|----|
| Prose Play 1-3 | The first paragraph by a speaker in a prose play | 1-3 | None |
| Prose Play 5-3 | Additional paragraphs immediately following the first by the same speaker in a prose play | 5-3 | None |
| Stage Directions 7-7 | The first paragraph of stage directions in a prose or verse play | 7-7 | None |
| Stage Directions 9-7 | Additional paragraphs immediately following the first paragraph of stage directions in a prose or verse play | 9-7 | None |
| Verse Play 1-5 | The first line by a speaker in a verse play | 1-5 | None |
| Verse Play 3-5 | Additional lines immediately following the first by the same speaker in a verse play | 3-5 | None |

### Miscellaneous Styles

This selection of style elements includes those that do not fit into
other categories.

It includes the Transcriber’s Notes styles and Box styles. Note that
these styles are special and require the user to select the entire set
of text to which they are applied first. Since the transcriber’s
note style adds the transcriber’s note symbols and the box styles add
box lines, the program must know where the user wants those to appear
and it learns this through the selection made by the user.

#### Miscellaneous Styles Specification Table

| Style Name | Description | Margins | Blank Line |
|----|----|----|----|
| Transcriber’s Note | Each paragraph of selected text is enclosed in transcriber’s note indicators | 7-5 | None |

#### Boxes Options Specification Table

Within the Miscellaneous Styles are several options for Boxes.

| Style Name | Description | Blank Line |
|----|----|----|
| Box | Selected text appears within a top and bottom box line | Before the top box line & After the bottom box line |
| Color Box | Selected text appears within a top and bottom box line, and the color you type in the pop-up appears within transcriber’s notes on the top line | Before the top box line & After the bottom box line |
| Full Box | Selected text appears within a top and bottom full box line (the exterior borders for a set of nested boxes) | Before the top box line & After the bottom box line |
| Full Color Box | Selected text appears within a top and bottom full box line (the exterior borders for a set of nested boxes), and the color you type in the pop-up window appears within transcriber’s notes on the top full box line | Before the top box line & After the bottom box line |

## Appendix B: Shortcut Key Combinations

| Key Combination | Description |
|----|----|
| FILE OPERATIONS |  |
| Ctrl + N | Create a new document |
| Ctrl + O | Open a document |
| Ctrl + W | Close a document |
| Alt + F4 | Quit BrailleBlaster |
| Ctrl + S | Save the document |
| Ctrl + Shift + S | Save the document in a custom location |
| Ctrl + P | Print a document |
| Ctrl + E | Emboss a document |
| Alt + Home | Open the Braille Preview |
| Shift + F10 | Open the context menu (same action as when you right-click) |
| CTRL + + | Increase font size 1 point |
| CTRL + - | Decrease font size 1 point |
| EDITING |  |
| Ctrl + Z | Undo the last action |
| Ctrl + Y | Redo the last action |
| Ctrl + X | Cut the selected text |
| Ctrl + C | Copy the selected text |
| Ctrl + V | Paste copied text |
| Ctrl + F | Open the Find and Replace window |
| F3 | Find the next instance of the last search |
| Shift + F3 | Find the previous instance of the last search |
| Shift + Enter | Insert Line Break |
| Ctrl + Enter | Insert Page Break |
| Ctrl + 5 | Convert text to Print Page Number |
| Ctrl + K | Insert or edit a link |
| Ctrl + Space | Insert non-breaking space (represented as a white rectangle with a black outline in the print view) |
| Ctrl + R | Repeat last style applied |
| Ctrl + T | Correct Braille translation |
| Alt + X | Six Key Mode |
| Ctrl + M | Math Translation Toggle |
| Ctrl + D | Direct Translation |
| Ctrl + Shift + T | Uncontracted Translation |
| Ctrl + F2 | Wrap Prose |
| Ctrl + Shift + F2 | Edit Line Number |
| NAVIGATION |  |
| Alt + P | Toggle Print View |
| Ctrl + G | Open the Go To Page window |
| Ctrl + Home | Go to the beginning of the current document |
| Ctrl + End | Go to the end of the current document |
| Alt + End | Open the Book Tree |
| Ctrl + Down | Go to the Next Element |
| Ctrl + Up | Go to the Previous Element |
| Page Up | Previous Page |
| Page Down | Next Page |
| F6 | Go to the next open document |
| Shift + F6 | Go to the previous open document |
| Ctrl + Shift + K | Open Bookmarks |
| Ctrl + Click | Open a link or image placeholder |
| TYPEFORMS |  |
| Ctrl + B | Bold |
| Ctrl + I | Italic |
| Ctrl + U | Underline |
| Shift + Alt + S | Script |
| Shift + Alt + 1 | Transcriber-Defined Typeform 1 |
| Shift + Alt + 2 | Transcriber-Defined Typeform 2 |
| Shift + Alt + 3 | Transcriber-Defined Typeform 3 |
| Shift + Alt + 4 | Transcriber-Defined Typeform 4 |
| Shift + Alt + 5 | Transcriber-Defined Typeform 5 |
| LOADOUTS |  |
| Ctrl + Shift + 0 | Set Miscellaneous style loadout |
| Ctrl + Shift + B | Set Basic style loadout |
| Ctrl + Shift + C | Set Caption style loadout |
| Ctrl + Shift + H | Set Heading style loadout |
| Ctrl + Shift + L | Set Lists style loadout |
| Ctrl + Shift + P | Set Poetry style loadout |
| Ctrl + Shift + A | Set Plays style loadout |
| Ctrl + Shift + G | Set Glossary style loadout |
| Ctrl + Shift + E | Set Exercise Material style loadout |
| Ctrl + Shift + I | Set Index style loadout |
| Ctrl + Shift + U | Set Numeric style loadout |
| Ctrl + Shift + N | Set Notes style loadout |
| ALT + NUMBER 1-8 | Apply the style level corresponding to that number for the current loadout |
| MISCELLANEOUS |  |
| F1 | Open BrailleBlaster User Guide |

## Appendix C: Troubleshooting Embosser Issues

If you encounter issues with the embossed output when embossing a
document, please follow the below steps.

### Confirm Correct Embosser Configuration

In your embosser configuration in BrailleBlaster check that the
manufacturer and model settings exactly match the embosser you are
using. Embossers with similar model names may interact with
BrailleBlaster in very different ways, so it is important that you
select the exact model.

### Try Using Generic Text Embosser Support

If your embosser model is not listed in BrailleBlaster, or embossing
does not work correctly when you select your specific embosser model,
then try the generic text embossing support. Go to Settings \> Embosser
Settings, select your embosser configuration and press the Edit button.
In your embosser configuration in BrailleBlaster select “Generic” for
the manufacturer and “Text only” for model.

When changing to generic text embosser support, it is important you
correctly configure your embosser’s internal settings for the paper size
and margins for the document you want to emboss. This is done by
using software provided by your embosser’s manufacturer or by using the
buttons on the embosser itself. For details on how to alter your
embosser’s internal settings, please refer to the user guide for your
embosser.

### Tweak Advanced Embosser Options

If generic text embosser support has not resolved your embossing issue,
then it is possible to adjust how generic text embossing support works
by altering the advanced embosser options. The values to be used depend
upon the embosser being used. Below is some information about the
different options and some recommended values for some embosser models.

#### Advanced Embosser Options

- Add margins: Whether BrailleBlaster should insert spaces and new lines
  in the embossed output to emulate the margins. If you set this to
  true, then your embosser should expect the lines to be longer than the
  braille and the number of lines per page to be greater to account for
  the margins. It is recommended to set this to false and configure
  margins in your embosser’s internal settings.
- Pad page: When set to true, for pages which do not have all lines used
  by braille, BrailleBlaster inserts new line characters for each
  empty line at the end of the page. This option is most useful for
  embossers which do not use form feed characters to identify new pages
  and instead rely on counting number of lines. For most embossers you
  should set this to false.
- Form feed on full page: Whether BrailleBlaster should insert the form
  feed sequence at the end of a full page. For most embossers this
  should be set to false.
- End of line: The byte sequence for the end of the line. For most
  embossers set this to \r\n but for some embossers \n may be required.
  See the below list of embossers for embosser-specific recommendations.
- End of page: The byte sequence for the end of a page. For many
  embossers this should be set to \f; however, some models may need a
  different value, see the below embosser-specific recommendations.
- Header: A byte sequence which is sent to the embosser before the
  braille. This may be useful if your embosser needs a sequence of bytes
  to configure a mode/setting or simply state the start of an emboss
  job. In most cases it is recommended to keep this empty.
- Footer: A byte sequence to be sent at the end of an emboss job. For
  most embossers this should be left blank; however, some embossers do
  require a value, see the below embosser-specific list for details.

#### Embosser-Specific Recommended Values

##### Enabling Technologies

| Model             | End of line | End of page | Footer |
|-------------------|-------------|-------------|--------|
| Phoenix Gold      | \r\n        | \r\n\f      | \x1a   |
| Phoenix Silver    | \r\n        | \r\n\f      | \x1a   |
| Cyclone           | \r\n        | \r\n\f      | \x1a   |
| Trident           | \r\n        | \r\n\f      | \x1a   |
| BookMaker         | \r\n        | \r\n\f      |        |
| Braille Express   | \r\n        | \r\n\f      |        |
| Thomas            | \r\n        | \r\n\f      |        |
| Thomas Pro        | \r\n        | \r\n\f      |        |
| ET                | \r\n        | \r\n\f      |        |
| Juliet Pro60      | \r\n        | \r\n\f      |        |
| Juliet Pro        | \r\n        | \r\n\f      |        |
| Juliet Classic    | \r\n        | \r\n\f      |        |
| Romeo 25          | \r\n        | \r\n\f      |        |
| Romeo Pro50       | \r\n        | \r\n\f      |        |
| Romeo Attache     | \n          | \n\f        |        |
| Romeo Attache Pro | \n          | \n\f        |        |
| Romeo 60          | \r\n        | \f          | \x1a   |
| Juliet 120        | \r\n        | \f          | \x1a   |

##### Index Braille

| Model         | End of line | End of page | Footer |
|---------------|-------------|-------------|--------|
| Basic-D V5    | \r\n        | \f          | \x1a   |
| Basic-D V4    | \r\n        | \f          | \x1a   |
| Everest-D V5  | \r\n        | \f          | \x1a   |
| Everest-D V4  | \r\n        | \f          | \x1a   |
| BrailleBox V5 | \r\n        | \f          | \x1a   |
| BrailleBox V4 | \r\n        | \f          | \x1a   |
| Fanfold V5    | \r\n        | \f          | \x1a   |

```{include} command_line.md
```
