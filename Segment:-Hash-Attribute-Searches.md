One of the more powerful YAML Path segment types, Hash attribute searches enable users to select from a Hash's immediate children only those which match some criteria.  This includes searching attributes of an array of hashes.  There are three forms of this search:

* Search the value of a named attribute in each element of an array-of-hashes
* Search the value of a named attribute
* Search the Hash's key names

The general form of a search is `KEY[ATTRIBUTE OPERATOR TERM]` with white-space being optional, where:

* `KEY` is the name of the Hash to search; leave empty for searching the document root.
* `[` and `]` are both required.
* `ATTRIBUTE` is the name of the Hash's immediate child key (or one child key of each Hash in an Array of Hashes) to search values of, or `.` to search the names of those keys.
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

# Searching an Array of Hashes

```yaml
warriors:
  - name: Chi-chi Shiranui
    power_level: 5280
    style: Dragon fury
  - name: Goku Higashi
    power_level: 9001
    style: Z fight
  - name: Krillin Bogard
    power_level: 5280
    style: Fatal ball
  - name: Bulma Sakazaki
    power_level: 1024
    style: Super final
```

When searching an array-of-hashes, indicate which attribute to search and the search condition within a required `[]` pair.  Some examples using the YAML data above:

* Users could search for any `warriors` with a `power_level` over 9,000:  `warriors[power_level > 9000]`.  This would return a single-result Hash:

```
{"name": "Goku Higashi", "power_level": 9001, "style": "Z fight"}
```

* Searching for `warriors` with a `power_level` of exactly 5,280 using `warriors[power_level = 5280]` would return two Hash results:

```
{"name": "Chichi Shiranui", "power_level": 5280, "style": "Dragon fury"}
{"name": "Krillin Bogard", "power_level": 5280, "style": "Fatal ball"}
```

# Searching the Value of a Named Attribute

```yaml
car:
  make: Honda
  model: del Sol
  trim: VTEC
  color: Isle Green Pearl
  year: 1994
```

Perhaps more useful for validation purposes, YAML Path enables searching a named attribute of a Hash against a condition.  Using the `car` data above, a user might wish to validate that the "object" result is expected by comparing one of its attributes against a known condition.  For example:

* Does the result contain a `car` made after 1970?  `car[year > 1970]` returns `1994`; getting the value at all indicates the result is valid.
* Is the `car` a Ford?  `car[make = Ford]` returns nothing; getting no result from the query indicates the object does not match the expectation.

# Searching the Key Names of a Hash

```yaml
contrast_ct:
  appendicitis: .009
  colitis: .002
  diverticulitis: .015
  gastroenteritis: .007
  ileus: .227
  large_bowel_obstruction: .095
  peptic_ulcer_disease: .007
  small_bowel_obstruction: .355
  ulcerative_colitis: .010
```

YAML Path also enables searching a Hash's keys rather than their values.  Simply substitute a `.` for the attribute name in the search expression to indicate a key name search.  Using the `contrast_ct` sample above, a user could query for all results containing the word `bowel` with `contrast_ct[. % bowel]`.  This would return two results:

```
0.095
0.355
```

Bonus:  How might you determine why the patient with those contrast CT results visited the hospital with abdominal discomfort?  You could use a tool like yaml-paths, like so:

```
# Find results with a greater than 1 in 3 probability:
$ yaml-paths --search='>0.33' --values contrast_ct.yaml 
contrast_ct.small_bowel_obstruction: 0.355
```