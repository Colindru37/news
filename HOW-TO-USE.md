# Tesseract Reader: how to use it

Tesseract Reader reads the text out of PDFs and scans. It also works on the PDFs where copying the
text gives you nothing, or garbage. It uses the Tesseract OCR engine that already comes with your
automation software. Nothing to install, no DLL to copy: import the object and it works.

This is the short guide. `TESSERACT-READER.md` has every detail.

## Step 1: import it

Import `vbo/BPA Object - Utility - Tesseract Reader.xml`.

(`vbo/test/...Test 6.xml` is the same object under another name, for test tools that remember an
old version. Processes use the real one.)

## Step 2: check the machine

Run the action **Check Setup** with all inputs empty.

- **Ready** = `True`: you're good.
- **Languages** shows which languages this machine can read, for example `deu, eng, ita, spa`.
- **Problem** tells you what's wrong if Ready is `False`.

Do this once per machine. Nothing else to set up.

## Step 3: read a file

Action **Extract Text**. Fill in:

| Input | Put | Example |
|---|---|---|
| Input File | Full path of the PDF or image | `C:\in\statement.pdf` |
| Language | The language(s) of the document | `eng`, `deu+eng`, `all` |

Leave everything else empty. You get:

| Output | What it is |
|---|---|
| Text | All the text of the file |
| Pages | A table, one row per page: Page, Method, Text, Note, Confidence |
| Pages Read By OCR | How many pages had to go through OCR |

That's it. It decides page by page: typed text is read directly (fast, exact), pictures and
garbage text go through OCR.

## The Language input

- Codes joined with `+`: `eng`, `deu`, `ita`, `spa`, `ara`, `ron`. Names work too: `german`,
  `italian`, `spanish`, `romanian`, `arabic`.
- **Empty** = English.
- **`all`** = every language installed on this machine (the list Check Setup shows). Use it when you
  don't know the language. It's slower, and a little less exact, than naming the right language.
- Best results: name only the one or two languages the document really uses.
- A language that's not installed gives an error that says which folder it looked in. It never
  quietly reads with fewer languages.

Need a language that isn't there? Copy its `xxx.traineddata` file (from the `tessdata` repository of
the tesseract-ocr project on GitHub, the one for Tesseract 4.0) into the `tessdata` folder next to
`tesseract-4.0.0.exe`. That's copying a file, not installing. If you're not allowed to write there,
make your own folder with the files, add `eng.traineddata` to it, and give it in **Tessdata Folder**.

## Extra inputs of Extract Text, when you need them

| Input | Set it when | Example |
|---|---|---|
| Output File | You want the text in a `.txt` file too | `C:\out\statement.txt` |
| Keep Layout | The page has columns or tables and you need what stood next to what | `True` |
| Force OCR | The text comes out as garbage but the page says `text` | `True` |
| Pages | You only need some pages | `1-3`, `2,5`, `4-` (4 to the end) |
| Password | The PDF is protected | |

The `.txt` file is UTF-8 with Windows line breaks, opens fine in Notepad, Arabic and diacritics
included. Missing folders are created, an existing file is replaced.

## Reading the Pages table

- **Method**: `text` (typed text, read directly), `ocr` (read by OCR), `text+ocr` (both on the page),
  `none` (blank page), `failed` (couldn't be read, Note says why).
- **Confidence**: how sure Tesseract is, 0 to 100. `-1` when OCR wasn't needed. Clean scans are
  above 85. Below 60, a person should look at the page. A process can use this to send bad scans
  for review.
- **Note**: anything special, like "the page was turned 180 degrees to be read".

## The other actions

| I want to... | Action | Inputs on top of Input File | You get |
|---|---|---|---|
| Know if a PDF needs OCR before doing anything | **Check Text** | Password | Needs OCR (`True`/`False`), Pages Needing OCR, Summary, Pages (Page, Kind, Needs OCR, Note). About a second, no Tesseract needed. |
| Find a word or phrase, scans included | **Find Text** | Text (e.g. `IBAN`), Language | Found, Count, Matches (Page, Text, Line) |
| Find a pattern, like an IBAN or a date | **Find Text** | Text = the pattern, Is Pattern = `True`, Language | same |
| Cut a scanned batch into one file per statement | **Split By Text** | Output Folder, Text (the header each statement starts with), Prefix, Language | Files (the paths made) |
| Cut a batch into one file per client number | **Split By Pattern** | Output Folder, Pattern e.g. `Client no\.?\s*(\d+)`, Language | Files, named `4711.pdf`, `815.pdf`... |

**Check Text** kinds: `text` (reads fine), `scan` (a picture), `unreadable text` (garbage when
copied), `text and scan`, `blank`.

Useful patterns:

| To find | Pattern |
|---|---|
| A client number after "Client no" | `Client no\.?\s*(\d+)` |
| A German IBAN | `DE\d{2}(?: ?\d{4}){4} ?\d{2}` |
| A date like 31.03.2026 | `\d{2}\.\d{2}\.\d{4}` |
| An amount like 1.250,00 | `\d{1,3}(?:\.\d{3})*,\d{2}` |

## What it reads

- Scanned PDFs, and PDFs whose text pastes as garbage (fonts like `T3Font_0`).
- Normal PDFs: typed text is read directly.
- Images: TIFF (all pages), JPEG, PNG, BMP, GIF. Phone photos are turned upright first.
- Pages scanned upside down or sideways: turned before reading.
- Protected PDFs, with the password.

## What it can't do

- Handwriting.
- Scans saved as JBIG2 or JPEG 2000 (rare): those pages come back `failed`, with a note.
- Bold, colours, boxes: the output is plain text.
- Splitting image files: turn them into a PDF first.

## Good to know

- Speed: typed pages are instant, OCR pages take a few seconds each. Use **Pages** on long files.
- Every action stops with a clear error when something is wrong (file missing, wrong password,
  missing language). Nothing half-done is left behind.
- Updates never rename or change an action or input you already use. New things get new names.
