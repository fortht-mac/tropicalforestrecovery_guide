# Notes on this Repository's Setup

## Creating the repository

- Created in GitHub in an online browser
- Included README

## Cloning the repository in a version-controlled RStudio project

- RStudio –\> File –\> New Project –\> Version Control –\> Git
  - Copy/Pasted the [repository
    link](https://github.com/fortht-mac/tropicalforestrecovery-guide)
    from the browser GitHub Page

## Setting up the README

- Original README was .md, wanted .Rmd. In Console:
  - `install.packages("usethis")`
  - `library(usethis)`
  - `use_readme_rmd()`
    - Edited the README template to describe this project.
- Later reversed this change. My project doesn't code in R, so there is
  no need for the duplicate .Rmd / .md. Therefore, .Rmds are deleted,
  and only .md are used henceforth. Instead of knitting/preview, the
  view is toggled between Source and Visual before pushing.

## Making edits

- Editing only in RStudio.
- Creating new files/folders, editing files, etc.
- Commit changes, document the changes as the commit message, push
  changes to main branch.
