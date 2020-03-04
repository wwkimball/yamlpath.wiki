YAML Path provides some segment types which support search expressions.

The general form of a search is `KEY[ATTRIBUTE OPERATOR TERM]` with white-space being optional, where:

* `KEY` is the name of the node (Hash, Array, or Array of Hashes) to search; leave empty for searching the document root.
* `[` and `]` are both required.
* `ATTRIBUTE` has four applications:
  * When searching Hashes, this is the name of the Hash's immediate child key of which to search the value.
  * When searching Hashes, set to `.` in order to search the names of the Hash's immediate child keys.
  * When searching Arrays of Hashes, this is the name of one child key appearing in each child Hash, the value of which is to be searched.
  * When searching Arrays of scalar values, this is always `.` to indicate a search against each element.
* `OPERATOR` is one of the [Supported Search Operators](#supported-search-operators) listed below.
* `TERM` is the value to seek.  If the term contains white-space, it must use String demarcation (`'` or `"`).  If the term is a Regular Expression, it must use any non-white-space demarcation symbol.  Escape symbols (`\`) are permitted within String values but become a literal part of Regular Expressions rather than an escape symbol.

# Supported Search Operators

The following search operators are supported in all Hash attribute searches:

* `=` (or `==`):  tests for identical values.
* `<`: returns results less than a test value.
* `>`: returns results greater than a test value.
* `<=`: returns results less than or equal to a test value.
* `>=`: returns results greater than or equal to a test value.
* `^`: returns results which start with a given term.
* `$`: returns results which end with a given term.
* `%`: returns results which contain a given term.
* `=~`: returns results which match a Regular Expression.  For this special operator, the next non-white-space character becomes the Regular Expression demarcation symbol, marking both the start and end of the expression.  While the most popular symbol is the `/`, virtually any symbol can be used provided the symbol does not appear within the expression.  Note that within the regular expression, escape symbols are not possible and will instead become a literal part of the expression.
* `!`: inverts the search.  This special symbol can appear anywhere before the search operand, though it is most often placed immediately before the operator it inverts.  Double-inversion is meaningless -- most likely a composition error -- so it is deliberately trapped and will generate an exception.

Non-demarcated white-space symbols are removed from search expressions.  When the test value must contain white-space characters, demarcate the test value as any String using `'` or `"` pairs: `hash[attribute = "string with spaces"]`.

# Useful Search Tricks

Here are some search expressions which may be especially useful to some needs.

* When searching through nested Hash structures, you can use `[.!='']` to select every child of the present Hash.  It translates to, "select each value for which the name of its key is not empty".