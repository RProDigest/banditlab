## Resubmission

This is a resubmission. In this version I have:

* Added a `\value` section to `reexports.Rd`, describing what the
  re-exported `as_tibble()` and `autoplot()` return.
* Expanded the `\value` sections of all other exported functions to state
  the class of the returned object, its structure (the elements of each
  S3 list or the columns of each tibble) and what the output means.

The only Rd files without a `\value` section are `banditlab-package.Rd`
(the package overview) and `regret_definitions.Rd` (a concept page
defining the regret metrics); neither documents a function.

## R CMD check results

0 errors | 0 warnings | 2 notes

* checking CRAN incoming feasibility ... NOTE
  Maintainer: 'Mubanga Nsofu <RProDigest@protonmail.com>'
  New submission

  Possibly misspelled words in DESCRIPTION: Barto, Lattimore, Szepesvari

  These are author surnames in the cited references (Lattimore and
  Szepesvari, 2020; Sutton and Barto, 2018) and are spelled correctly.

* checking for detritus in the temp directory ... NOTE
  Found the following files/directories: 'lastMiKTeXException'

  This file is written by the local MiKTeX installation while building
  the PDF manual, which itself builds without problems. It does not occur
  on the GitHub Actions or win-builder checks.

## Test environments

* local: Windows 11 x64, R 4.5.0 (`devtools::check(remote = TRUE, manual = TRUE)`)
* GitHub Actions: macOS (release), Windows (release),
  Ubuntu (devel, release, oldrel-1) -- all OK
* win-builder: R-devel (2026-11-06 r90845 ucrt) -- 1 NOTE (new submission)

## Downstream dependencies

None (new package).
