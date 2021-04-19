1. [Introduction](#introduction)
1. [Available Keywords](#available-keywords)

## Introduction

In addition to [[Search Expressions]], YAML Path also provides some search **keywords** since version 3.5.0.  Like programming language keywords, these are reserved words written in a specific notation form so as to avoid interference with other YAML Path expressions.

The general form of a keyword-based search is `[KEYWORD(PARAMETERS)]` with optional white-space, where:

* The outermost `[]` pair is mandatory.
* `KEYWORD` is one of the reserved [Available Keywords](#available-keywords).
* The following `()` pair is mandatory, even when no parameters are passed.
* `PARAMETERS` is a comma-delimited set of parameters passed to the search keyword's function.  In documentation, optional parameters are denoted by using a `[]` pair around parameters which can be omitted when not needed.

Some keywords support inversion, where nodes _not_ matching the search are matched instead of those that do.  Inversion is denoted by adding a `!` prefix before the keyword itself, like `[!KEYWORD(PARAMETERS)]`.

## Available Keywords

The available Search Keywords include:

* `has_child(NAME)`:  Match nodes having a named, immediate child.  This can be inverted using the `!` prefix.
* `parent([STEPS])`:  Step up to the present node's immediate parent, or take multiple STEPS.  This cannot be inverted.

