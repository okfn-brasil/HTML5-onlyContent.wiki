

to-do-urgent, a source-code Guide

* Use "container" for many open data formats, https://github.com/substance/dar
* checksum no navegador! https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity
* Phrasing_content! and palpable https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Content_categories#Phrasing_content  and #Palpable_content

### Source-code Style Guide 
... style guide for XHTML5 soruce code... Aims: to enhance "human-readable" and "stable checksum" characteristics of  HTML5-onlyContent.

* UTF-8 (no BOM!)
* add the following configuration setting to protect your git repo from Windows line endings (CRLF) creeping in `git config --global core.autocrlf true`. [soruce](https://github.com/gusaiani/elixir_style_guide/blob/master/README_ptBR.md)

* Use two spaces per indentation level. No hard tabs. ([Allman style](https://en.wikipedia.org/wiki/Indentation_style#Allman_style))

* Use spaces around operators, after commas, colons and semicolons. Examples: "1 + 1 = 2" (not "1+1=2"), "hello, etc." (not "hello ," or "hello,etc").

* Do not use spaces after non-word operators that only take one argument; or around the range operator. Examples: "-1" (not "- 1"), "range 1..10" (not "1 .. 10").

* Use blank lines before (or between close/open) `<section>`, `<article>`, `<html>`, etc. big-blocks.

* Run single-line `<p>...</p>`, `<li>...</li>`, etc. all other "independent blocks". <br/>`<div>`  is the only that have some contextual decision rules. Use `<br/>` at end-of-line (so string "etc_content <br/>\n").

* Run inline all formating marks as `<b>`, `<i>`, `<span>`, etc. 

* ident ul/li, ol/li, etc. div/p, section/p, etc. pairs.

* etc: pick good names and ID values; indent consistently; not limit line length (! all editor today have wrap and grep runs better with all in one line); standardize character case to lower for tags and attributes; not use comments.

Other interesting soruces:
* https://google.github.io/styleguide/xmlstyle.html
* https://google.github.io/styleguide/htmlcssguide.html = https://github.com/google/styleguide/blob/gh-pages/htmlcssguide.html
* SciELO JATS guide
* ...
----

## Other

to-do: melhor que [onlyContent-filter.xsl](https://github.com/okfn-brasil/HTML5-onlyContent/blob/master/src/onlyContent-filter.xsl), que resultou ser instável, usar efetivamente uma array de XPathes ou um `domXPath-clean.csv` para comentar e implementar o limpador padronizado.

Lembretes:

* https://softwareengineering.stackexchange.com/a/272619/84349
* pandoc
* diretivas de apoio apesar de em desuso, https://www.w3.org/TR/html-polyglot

Only-content iniciatives:

* NLM only-content = sem menus ou navegação no miolo, https://www.nlm.nih.gov/web/documentation/TemplateDocumentation/HTML_Only.html ver também [NLM-site specs](https://www.nlm.nih.gov/web/documentation/nlmheader.html).

* Javascript gerando HTML normalizado e auto-contido, https://github.com/remy/inliner
* https://tools.ietf.org/html/rfc7992

* ... questões sobre self-contained: 
   - https://www.e-junkie.com/forum/t/self-contained-html-file/8468/2
   - https://stackoverflow.com/q/41773616/287948

Other:

* https://www.w3.org/TR/html-polyglot/
* https://en.wikipedia.org/wiki/Mozilla_Archive_Format (.MAF file for zipped multipart)
* HTML MIME auto-contido: https://en.wikipedia.org/wiki/MHTML  (usando [Data_URI_scheme](https://en.wikipedia.org/wiki/Data_URI_scheme))

.. URNs:
* URN https://tools.ietf.org/rfc/rfc8254.txt
* URN https://tools.ietf.org/rfc/rfc8141.txt