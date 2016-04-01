## First edition

The book was written in ASCIIDOC format.  [All of the files are housed in this repo](https://github.com/shiffman/The-Nature-of-Code-archive) and the book was generated with [Magic Book](https://github.com/runemadsen/Magic-Book-Project).  The key files to look at here are probably [the HTML/CSS for the PDF](https://github.com/shiffman/The-Nature-of-Code-archive/tree/master/raw/noc_pdf) and [the HTML](https://github.com/shiffman/The-Nature-of-Code-archive/tree/master/raw/noc_html) versions of the book.

## Current state

[This very repo](https://github.com/shiffman/The-Nature-of-Code/) has the files converted to HTML and recent fixes to the book.  This is the repo to work from, the "archive" is just for reference and to pull over fonts, CSS, etc.  The repo has also been reconfigured to work with [Magic Book 2](https://github.com/magicbookproject/magicbook).

## Goal

The references for what things should look like when all is said and done are here:
   * PDF: [noc.1.0_12.6.12.pdf](https://www.dropbox.com/s/s30pqmpii8yqph0/noc.1.0_12.6.12.pdf?dl=0)
   * HTML: [The "book" directory of the natureofcode.com repo](https://github.com/shiffman/natureofcode.com/tree/gh-pages/book) shows the desired HTML output.

## To do
The missing pieces I see are:

1. Refactor and redo CSS to work with new magic book rendering process.
2. Get math formula rendering working.
3. Get static PNGs for PDF and JS/Canvas for HTML working.
4. Deal with code comment formatting and placement.  (This was done before with [Rocco](https://github.com/rtomayko/rocco), likely need a new solution.)
