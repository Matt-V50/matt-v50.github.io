# Build the CV and publish the PDF to the site.
#   make        -> compile Li_Huibin_CV.tex into build/ and copy the PDF to ../../assets/cv/
#   make clean  -> remove build/
NAME := Li_Huibin_CV

all:
	latexmk -lualatex -interaction=nonstopmode -outdir=build $(NAME).tex
	@pages=$$(pdfinfo build/$(NAME).pdf | awk '/^Pages:/{print $$2}'); \
	  if [ "$$pages" != "1" ]; then echo "WARNING: CV is $$pages pages (should be 1)"; fi
	cp build/$(NAME).pdf ../../assets/cv/$(NAME).pdf

clean:
	latexmk -C -outdir=build $(NAME).tex

.PHONY: all clean
