.RECIPEPREFIX = >
DOC = relatorio-posdoc

all: $(DOC).pdf

$(DOC).pdf: $(DOC).tex $(DOC).bib $(wildcard Fotos/*)
> pdflatex -interaction=nonstopmode $(DOC)
> biber $(DOC)
> pdflatex -interaction=nonstopmode $(DOC)
> pdflatex -interaction=nonstopmode $(DOC)

view: $(DOC).pdf
> xdg-open $(DOC).pdf

clean:
> rm -f $(DOC).{aux,bbl,bcf,blg,log,out,run.xml,toc,lof,lot}

distclean: clean
> rm -f $(DOC).pdf

.PHONY: all view clean distclean
