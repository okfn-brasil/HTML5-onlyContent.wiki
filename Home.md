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