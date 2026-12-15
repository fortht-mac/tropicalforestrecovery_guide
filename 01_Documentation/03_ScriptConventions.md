# Script Conventions

The scripts in this workflow are split across two interfaces and two
coding languages:

- Google Earth Engine (GEE): JavaScript, one contiguous code block.

- Google Colab: Python, split into code blocks in a Jupyter notebook
  with Markdown text interspersed.

Across both platforms, the scripts are rigorously commented and
sectioned to improve legibility and transparency, following analagous
conventions between scripts.

Variable naming conventions are also designed to be legible, including
data sources and clear descriptors, separated_with_underscores. Major
variable/table field output conventions are detailed in the [Data
Dictionaries](https://github.com/fortht-mac/tropicalforestrecovery_guide/tree/main/01_Documentation/DataDictionaries).

------------------------------------------------------------------------

## Prompts / Code to Change

Any prompt for the user to adjust code is indicated near the top with
"\>\>\>" and capital letters.

*GEE JavaScript example:*

```         
// >>> EXAMPLE PROMPT: UPDATE A VARIABLE >>>
variabletochange = 1; // Edit the value

// >>> EXAMPLE PROMPT: TOGGLE A VARIABLE BETWEEN OPTIONS >>>
//variabletotoggle = TRUE; // Comment one of these out
variabletotoggle = FALSE;
```

*Colab Markdown/Python example:*

##### \>\>\> EXAMPLE PROMPT: UPDATE A VARIABLE \>\>\>

```         
variabletochange = 1 # Edit the value
```

##### \>\>\> EXAMPLE PROMPT: TOGGLE A VARIABLE BETWEEN OPTIONS \>\>\>

```         
#variabletotoggle = TRUE # Comment one of these out
variabletotoggle = FALSE
```

------------------------------------------------------------------------

## Section Breaks, Headers, and Comments

Horizontal lines are used to break up code sections, with visual
emphasis by header order. Lines are preceded with a `//` in GEE and `#`
in Colab to make them comments.

Within major sections, single-line comments are often used to precede
steps with a descriptive header. These follow a hierarchical order of
increasing comment-delimiters (/ in GEE, \# in Colab).

There are also often comments in-line that provide more context on what
the code in that line does.

*GEE JavaScript example:*

```         
// ____________________________________________________
// ====================================================
// Major section break
// ====================================================

// ====================================================
// DATASET CATEGORY HEADER ||||||||||||||||||||||||||||
// ====================================================

// ----------------------------------------------------
// DATASET AND PURPOSE
// Data Access: [Link]

// Process step ---------------------------------------

// First-order header
fakevariable = 4; # Assign a variable as an example

/// Second-order header

//// Third-order header (etc.)

/// Process sub-step - - - - - - - - - - - - - - - - - 
```

*Colab Markdown/Python example:*

------------------------------------------------------------------------

------------------------------------------------------------------------

## Major Section

#### Sub-header

```         
# This is a code block
```

#### Another sub-header

```         
# New code block with more steps

# ==================================================
# MAJOR PROCESS HEADER |||||||||||||||||||||||||||||
# ==================================================

# First-order header
fakevariable = 4 # Assign a variable as an example

## Second-order header

### Third-order header (etc.)

# Major section break =============================

## Subsection break -------------------------------

### Smaller subsection break - - - - - - - - - - - 
```
