1. [Introduction](#introduction)
1. [Available Keywords](#available-keywords)

## Introduction

In addition to [[Search Expressions]], YAML Path also provides some search **keywords** since version 3.5.0.  Like programming language keywords, these are reserved words written in a specific notation so as to avoid interference with other YAML Path expressions and segments.

The general form of a keyword-based search is `[KEYWORD(PARAMETERS)]` with optional white-space, where:

* The outermost `[]` pair is mandatory.
* `KEYWORD` -- lower-case, case-sensitive -- is one of the reserved [Available Keywords](#available-keywords).
* The following `()` pair is mandatory, even when no parameters are passed.
* `PARAMETERS` is a comma-delimited set of parameters passed to the search keyword's function.  In documentation, optional parameters are denoted by using a `[]` pair around parameters which can be omitted when not needed.  Individual parameters can be demarcated using quotation (`"`) or apostrophe (`'`) marks to preserve white-space and all special symbols can be escaped using a back-slash (`\`).

Some keywords support inversion, where nodes _not_ matching the search are matched instead of those that do.  Inversion is denoted by adding a `!` prefix before the keyword itself, like `[!KEYWORD(PARAMETERS)]`.

## Available Keywords

The available Search Keywords include:

* [`has_child(NAME)`](https://github.com/wwkimball/yamlpath/wiki/Search-Keyword:-has_child):  Match nodes having a named, immediate child.  This can be inverted.
* [`max(NAME)`](https://github.com/wwkimball/yamlpath/wiki/Search-Keyword:-max): Match nodes having the highest value in the named child field.  More than one node will be returned when they each have the same value.  This can be inverted.
* [`min(NAME)`](https://github.com/wwkimball/yamlpath/wiki/Search-Keyword:-min): Match nodes having the lowest value in the named child field.  More than one node will be returned when they each have the same value.  This can be inverted.
* [`name()`](https://github.com/wwkimball/yamlpath/wiki/Search-Keyword:-name): Match only the name of the present key, discarding any child nodes.  This cannot be inverted.
* [`parent([STEPS])`](https://github.com/wwkimball/yamlpath/wiki/Search-Keyword:-parent):  Step up to the present node's immediate parent, or take multiple STEPS.  This cannot be inverted.

If you'd like to see more search keyword capabilities added to YAML Path, please open a Feature Request Issue with the full description of the capability you seek.  Note however that where YAML Path already supports the described capability through other means, such a request _may_ be rejected after discussing this preceding capability unless it is agreed that the other means is onerous.