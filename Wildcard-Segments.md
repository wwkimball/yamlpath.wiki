1. [Introduction](#introduction)
1. [Match Every Immediate Child](#match-every-immediate-child)
    1. [Match Every Non-Empty Array Element and Every Non-Empty Hash Key](#match-every-non-empty-array-element-and-every-non-empty-hash-key)
    1. [Expand Collector Results](#expand-collector-results)
1. [Match Every Leaf Node](#match-every-leaf-node)
    1. [No Matter How Deep](#no-matter-how-deep)
    1. [Filtering the Traversal](#filtering-the-traversal)
1. [Search Shorthand](#search-shorthand)

## Introduction

There are three types of wildcard segments:

1. Match every immediate child.
1. Match every leaf node.
1. A convenience shorthand for [Array Element Searches](https://github.com/wwkimball/yamlpath/wiki/Segment:-Array-Element-Searches) and [Hash Attribute Searches](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Attribute-Searches).

## Match Every Immediate Child

This is a standalone `*` (single star) as a YAML Path segment.  It looks like `some.path.*` or `/some/path/*`.  More segments may follow it.

**This is identical to a Search segment where the search term is `[.!=""]`**.  This is important to remember because this specifically ignores empty-string values (but includes `null` values).  Such a search expression translates to "match every Hash key for which its name is not an empty-string and every Array element which is not an empty-string".  This operator also vertically expands results from Collectors, effectively breaking them out from an Array-per-line to one-Scalar-per-line.  If you place this inside a Collector, the results will still be collected into an Array.

### Match Every Non-Empty Array Element and Every Non-Empty Hash Key

When you just want every non-empty immediate child:

```yaml
---
array_values:
  - alpha
  - bravo
  - ''
  - 
  - charlie
  - delta

hash_structure:
  key1: value 1
  key2: value 2
  keyM: ''
  keyN:
  key3: value 3
  key4: value 4
```

Single star searches return:

* `array_values.*` or `/array_values/*`:

```text
alpha
bravo

charlie
delta
```

Notice that the empty-string element between "bravo" and "charlie" was omitted.  We cannot see it in this visual output, but the `null` value at 0-based index 3 was returned as a special control-character, `NULL`, which is printed as the hexadecimal `00`.  The `*` operator matches only non-empty-string elements from Arrays; since `null` isn't a string -- empty or otherwise -- it matches.  When you want the empty-string element in the results, use the `**` operator; it also returns the `null` element.

* `hash_structure.*` or `/hash_structure/*`:

```text
value 1
value 2


value 3
value 4
```

Notice that the empty value for "keyM" was included in the results, as was the `null` value for "keyN".  This is because -- against Hash data structures -- the `*` segment matches against *key* names, yielding whatever data they identify.

### Expand Collector Results

The `*` segment will also expand [Collector](https://github.com/wwkimball/yamlpath/wiki/Segment:-Collectors) results (breaking them out of Array form).  For example, `(array_values.*)+(hash_structure.*)` normally returns an Array:

```text
["alpha", "bravo", "charlie", "delta", "value 1", "value 2", "", "value 3", "value 4"]
```

Should you need to vertically expand the matches (say, to ingress them into an Array in a downstream process which doesn't readily parse JSON), you can add a `*` segment, like `((array_values.*)+(hash_structure.*))*` or `/(array_values.*)+(hash_structure.*)/*` to produce instead:

```text
alpha
bravo
charlie
delta
value 1
value 2

value 3
value 4
```

## Match Every Leaf Node

This is a standalone `**` (double star) as a YAML Path segment.  It looks like `some.path.**` or `/some/path/**`.  More segments may follow it.

This is a traversal segment which causes YAML Path operations to deeply traverse the document from that point.  When there are no further segments in the YAML Path, every leaf node (Scalar value) is matched.  When the YAML Path has at least one further segment, it (and all further segments) must match subsequent nodes (anywhere deeper than that point in the document) or none are matched.  Results can be collected.

### No Matter How Deep

When you want every leaf node (Scalar value) within the document from any point defined by the YAML Path prefix, use `**`.  When used at the document root, this will match every leaf node within the entire document.

```yaml
---
this:
  is:
    a:
      hash: data
    structure: with
  several: levels

another:
  hash:
    - with
    - its
    - own
  child:
    - nodes
    - and
    - data

yet_another_hash:
  - name: except
    property: this
  - name: one
    property: is
  - name: comprised
    property: of
  - name: an
    property: Array
  - name: of
    property: Hashes
```

Some examples of using `**`:

* `this.**` or `/this/**`

```text
data
with
levels
```

* `another.**` or `/another/**`:

```text
with
its
own
nodes
and
data
```

* `yet_another_hash.**` or `/yet_another_hash/**`:

```text
except
this
one
is
comprised
of
an
Array
of
Hashes
```

* `**` or `/**`:

```text
data
with
levels
with
its
own
nodes
and
data
except
this
one
is
comprised
of
an
Array
of
Hashes
```

### Filtering the Traversal

When you're not quite looking for **everything** in the document but don't know precisely where within the document the data-of-interest resides, you can filter the matches.  By adding further YAML Path segments after the `**` segment, you restrict matched nodes to only those which also match the following segments.  For example:

* Using the same sample document from above, suppose you know that *somewhere* within it resides a Hash named `a` with an immediate child named `hash`.  You want whatever *that* points at.  No matter how shallow or deeply the document, you can find it using `**.a.hash` or `/**/a/hash`.  This returns:

```text
data
```

* What if you just want everything within the document which has a `name` property?  Try `**.name` or `/**/name`.  With the sample data, this yields:

```text
except
one
comprised
an
of
```

* Suppose you know some ancestor and some descendant but you don't care what's between them?  You can use multiple traversal segments.  Against the sample data, try `this.**.a.**` or `/this/**/a/**`:

```text
data
```

## Search Shorthand

The `*` character now also serves as a wildcard character for key-names, Hash values, and Array value comparisons, converting the segment to a [Search Expression](https://github.com/wwkimball/yamlpath/wiki/Search-Expressions).  For example, a YAML Path like `abc.d*` becomes `abc[.^d]`, `abc.*f` becomes `abc[.$f]`, and `abc.*e*` becomes `abc[.=~/^.*e.*$/]`, and so on.
