Class Notes: November 18
================

Today’s session: [rticles and Practical Issues: Mathematical Notation
and
Figures](https://github.com/paezha/Reproducible-Research-Workflow/tree/master/Session-10-Rticles-Math-and-Figures)

------------------------------------------------------------------------

### New additions to this Repo

- In Console, typed `renv::install("rticles")` to get the package
  started.
- Restart the R session so that you get access to a new, updated
  template list including those from from the `rticles` package. There
  are options that are specific to different publishing journals.
  - Create a new R Markdown document (via File) \> From Template \> I
    named mine **paper-pnas**
    - Template includes an Rmd with summary info about the
      author/abstract/etc, metainfo, and a bibliography file (there’s
      .bib, .cls, and .bst - all different formats for bib files). It’s
      pre-populated based on a sample manuscript.

    - I tried to knit, it was mad about things being out of sync, ran
      `renv::snapshot()`

      - Trying to follow debugging tips
        [here](https://yihui.org/tinytex/r/#debugging) per the error
        message I got.
        - Update LaTeX? \> Didn’t work
        - Reinstall tinytex? \> Nothing changes
        - Update tinytex? \> Nothing
        - Add this to the top of the Rmd? \> PDF doesn’t auto pop-up,
          but it does get created!

        <!-- -->

            output:
              rticles::pnas_article:
                  keep_tex: true #new
            header-includes: #new
              - \newcommand{\pandocbounded}[1]{#1} #new

    - There are issues for everybody! Although Antonio can at least
      knit. Anyway we move on…

### References

- In the Rmd, you can start typing in LaTeX equations as
  $$ y = \frac {Ax^2}{\sqrt q} $$.
- You can create an equation “variable” that’s easy to reference as so
  (somewhere in the Rmd, I guess):

<!-- -->

    Here is Equation 1 \ref{eq:equation-squares}:
    \begin{equation}
    \label{eq:equation-squares}
    y^2 = x^2 + z^2
    \end{equation}

    Here is Equation 2 \ref{eq:equation-addition}:
    \begin{equation}
    \label{eq:equation-addition}
    y = a + b + c
    \end{equation}

- Bibliographic references are crucial, too.
  - Writing out the whole reference info each time is tedious, but you
    can use Google Scholar (or similar) to copy all the correctly
    formatted BibTex info!
  - From there, you can paste it into the .bib file.

<!-- -->

    bibiliography: [pnas-sample.bib]

- There are references for citing R packages, too.
