Class Notes: Dec 02
================

Today’s session: [macdown: Writing a Thesis in R
Markdown](https://paezha.github.io/macdown/)

------------------------------------------------------------------------

### Setting up

    # Get LaTeX
    install.packages(c('tinytex', 'rmarkdown'))
    tinytex::install_tinytex()
    tinytex:::is_tinytex() 

    # Get pak
    install.packages("pak")
    pak::pkg_install("paezha/macdown")

    # Then restart

------------------------------------------------------------------------

### Working within the project

Create a project to work on your thesis! Do not nest your thesis as part
of another project, since this will confuse the directory structure. -
There will be a new option to create a **“Thesis Project using
macdown”**

#### **index.Rmd**

- Customize the information for the thesis in the YAML at the top here:
  name/title/abstract/etc
- As you build out your thesis, you can create .Rmd files for each
  component. The index should then reference each component.
  - E.g. **01-chap1.Rmd, 02-chap2.Rmd** - all out there in the overall
    directory along with bookdown, data, figure, .Rproj, template etc.

#### **template.tex**

- Code in all your formatting parameters, down to page numbering, title
  page, figure fonts, quotations, dedications, etc.
- Then there’s a giant Thesis Body where you can put everything.

#### **bookdown.yml**

- Additional info like book file name, chapter name which is helpful for
  numbering, and download options in different format options.

------------------------------------------------------------------------

Generally, make sure you version control along the way, and edit the
individual chapter R Markdown files as you go.

The output: **book.pdf** that contains your thesis, nicely formatted! -
It looks like this automatically generates the right blank pages,
contents, list of figures, etc. - the way that Mac specifies formatting
for theses.
