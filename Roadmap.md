## First edition

The book was written in ASCIIDOC format.  [All of the files are housed in this repo](https://github.com/shiffman/The-Nature-of-Code-archive) and the book was generated with [Magic Book](https://github.com/runemadsen/Magic-Book-Project).  The key files to look at here are probably [the HTML/CSS for the PDF](https://github.com/shiffman/The-Nature-of-Code-archive/tree/master/raw/noc_pdf) and [the HTML](https://github.com/shiffman/The-Nature-of-Code-archive/tree/master/raw/noc_html) versions of the book.

## Current state

[This very repo](https://github.com/shiffman/The-Nature-of-Code/) has the files converted to HTML and recent fixes to the book.  This is the repo to work from, the "archive" is just for reference and to pull over fonts, CSS, etc.  At one point I was considering using [Atlas](https://atlas.oreilly.com/) to generate the book so there are likely files in here for "default Atlas" themes etc.  These too can be ignored.

## Goal

The main goal of the project is to get the new repo rendering both a PDF version of the book and an HTML version.  (I would like to do Kindle too but that can come later.)  When all is said and done the results should look like:
   * PDF: [noc.1.0_12.6.12.pdf](https://www.dropbox.com/s/s30pqmpii8yqph0/noc.1.0_12.6.12.pdf?dl=0)
   * HTML: [The "book" directory of the natureofcode.com repo](https://github.com/shiffman/natureofcode.com/tree/gh-pages/book) shows the desired HTML output.

## Workflow
The way I see the job is as follows:

1. Go through all the repos and sort out what is what and get organized.
2. Get a workflow where [gulp-htmlbook](https://github.com/oreillymedia/gulp-htmlbook) renders 1 and 2 above (single PDF with [princeXML](http://www.princexml.com/) + multiple HTML files for [natureofcode.com/book](http://natureofcode.com/book/))
3. Re-integrate CSS themes.
4. Deal with code comment formatting and placement.  (This was done before with [Rocco](https://github.com/rtomayko/rocco), likely need a new solution.)
5. Deal with math formulas (this is minor)
6. Deal with getting HTML to show canvas with p5.js rather than image

There may be other, more preferable tools / methodology, I'm open to anything.
