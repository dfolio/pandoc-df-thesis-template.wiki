# pandoc-df-thesis-template — D. Folio [Pandoc] thesis template

This repository provides the D. Folio template for writing a thesis dissertation using [Pandoc], <http://pandoc.org>. Based on a “modified” markdown sources, this thesis template can deal with many outputs dialect basically supported by [Pandoc]:

- `pdf`: (**preferred**) output generated from (lua)[LaTeX];
- `html`: single (based solely on [Pandoc]) and multi (based on [Jekyll])  [HTML5] file, e.g. for web-publications;
- `epub`: [EPUB] v3 ebook;
- `docbook5`: XML/[DocBook] (v5) and HTML chunked files;
- `odt`: LibreOffice/OpenOffice OpenDocument [ODT];
- `docx`: Microsoft Word [DOCX];

> ## Important notice
> This template is not intended to be a standalone direct use template. Some basic behaviors that you may not want have been defined, and hardcoded in the `Makefile`. To *disable* some unwanted rules, it is necessary to know how to modify the `Makefile` properly.
> Feel free (under the CC-By-4.0 terms) to modify/adapt this template for your own purpose (I will appreciate some feedbacks).

[Pandoc]: http://pandoc.org
[LaTeX]: http://www.latex-project.org/
[HTML5]: http://www.w3.org/TR/html5/
[EPUB]: http://idpf.org/epub
[DocBook]: http://docbook.org/
[odt]: http://en.wikipedia.org/wiki/OpenDocument
[docx]: https://en.wikipedia.org/wiki/Office_Open_XML
[pp]: https://cdsoft.fr/pp/
[Jekyll]: https://jekyllrb.com/
[SASS]: https://github.com/sass/ruby-sass


