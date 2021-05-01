1. [Introduction](#introduction)
   1. [Syntax](#syntax)
   1. [Sample Data](#sample-data)
1. [Maximum from Groups of Hashes](#maximum-from-groups-of-hashes)
   1. [Second Maximum](#second-maximum)

## Introduction

The `[max([NAME])]` search keyword will match _child_ nodes which have -- or do not have, when inverted with `!` -- the maximum value in either:

* a named child key shared by multiple immediate-child Hashes (maps/dicts); or
* an entire present single-dimension Array (sequence/list).

Zero to many matches are made depending on how many nodes are evaluated and how many of those contain the maximum value.  So, it is possible for this keyword to match more than one node when they share the same maximum value.  When you really need only one match, you can use a [Collector](https://github.com/wwkimball/yamlpath/wiki/Segment:-Collectors) and [Array Element index](https://github.com/wwkimball/yamlpath/wiki/Segment:-Array-Elements) to filter the result to only the first match, demonstrated below.

Remember to place this keyword so that it operates against the _parent_ node of all children that are being evaluated.  Against Hash data, each child must have the named key; child nodes missing the key are ignored.  An exception is raised when this keyword is placed so that it would be forced to evaluate each child in isolation.  The examples below will demonstrate what this looks like.

### Syntax

`[max([NAME])]` accepts up to one parameter, `NAME`.  This parameter:

* is mandatory when evaluating Hash (map/dict) peers, specifying the exact -- case-sensitive -- name of the required child key; and
* must not be present when evaluating Array (sequence/list) elements.

### Sample Data

To illustrate, the example commands below will use this sample data as _max-examples.yaml_:

```yaml
---
# Consistent Data Types
prices_aoh:
  - product: doohickey
    price: 4.99
  - product: fob
    price: 4.99
  - product: whatchamacallit
    price: 9.95
  - product: widget
    price: 0.98
  - product: unknown

prices_hash:
  doohickey:
    price: 4.99
  fob:
    price: 4.99
  whatchamacallit:
    price: 9.95
  widget:
    price: 0.98
  unknown:

prices_array:
  - 4.99
  - 4.99
  - 9.95
  - 0.98
  - null

# Inconsistent Data Types
bare: value

bad_prices_aoh:
  - product: doohickey
    price: 4.99
  - product: fob
    price: not set
  - product: whatchamacallit
    price: 9.95
  - product: widget
    price: true
  - product: unknown

bad_prices_hash:
  doohickey:
    price: 4.99
  fob:
    price: not set
  whatchamacallit:
    price: 9.95
  widget:
    price: true
  unknown:

bad_prices_array:
  - 4.99
  - not set
  - 9.95
  - 0.98
  - null
```

## Maximum from Groups of Hashes

There are two groups of Hashes (maps/dicts) in the sample data:

* Arrays of Hashes (sequence-of-maps / list-of-dicts) at `prices_aoh` and `bad_prices_aoh`; and
* Hashes of Hashes (map-of-maps / dict-of-dicts) at `prices_hash` and `prices_hash`.

Each type of grouping has pros and cons versus the other type.  The `[max(NAME)]` Search Keyword can handle both in the same way.

Any search against either type occurs at the parent node of the grouping.  In the sample data above, that would be the `prices_aoh` or `prices_hash` nodes, like so:

```text
$ yaml-get --query='/prices_aoh[max(price)]' max-examples.yaml
{"product": "whatchamacallit", "price": 9.95}

$ yaml-get --query='/prices_hash[max(price)]' max-examples.yaml
{"price": 9.95}
```

Should you want only the maximum price value or only the name of the matching "product", add another [Hash Key Segment](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Keys) for the Array of Hashes and -- for the name -- a [`[name()]`](https://github.com/wwkimball/yamlpath/wiki/Search-Keyword:-name) Search Keyword for the Hash of Hashes because its children are uniquely identified their key names rather than the value of their own child identifier key:

```text
$ yaml-get --query='/prices_aoh[max(price)]/price' max-examples.yaml
9.95

$ yaml-get --query='/prices_hash[max(price)]/price' max-examples.yaml
9.95

$ yaml-get --query='/prices_aoh[max(price)]/product' max-examples.yaml
whatchamacallit

$ yaml-get --query='/prices_hash[max(price)][name()]' max-examples.yaml
whatchamacallit
```

### Second Maximum

This requires version 3.6.0 or higher.

For fun, what if you wanted only the second-maximum (second-highest) matches?  You could use [Collector Math](https://github.com/wwkimball/yamlpath/wiki/Segment:-Collectors#collector-math) to subtract the first-maximum (the highest) match and then get the maximum of the _remaining_ entries, like so:

```text
$ yaml-get --query='(prices_aoh)-(prices_aoh[max(price)])[max(price)]' max-examples.yaml
{"product": "doohickey", "price": 4.99}
{"product": "fob", "price": 4.99}
```

Notice in this case that there are two matches because both happen to share the same maximum "price" after the first-maximum has been removed from evaluation.  If you wanted only the first match, add [Collector](https://github.com/wwkimball/yamlpath/wiki/Segment:-Collectors) and [Array Index](https://github.com/wwkimball/yamlpath/wiki/Segment:-Array-Elements) Segments:

```text
$ yaml-get --query='((prices_aoh)-(prices_aoh[max(price)])[max(price)])[0]' max-examples.yaml
{"product": "doohickey", "price": 4.99}
```

As before, if you really only wanted to see the second-highest price, add another [Hash Key](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Keys) Segment to select the `price` node of the returned Hash (map/dict):

```text
$ yaml-get --query='((prices_aoh)-(prices_aoh[max(price)])[max(price)])[0].price' max-examples.yaml
4.99
```
