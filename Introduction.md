# YAML Path

**What is a YAML Path**?  A YAML Path is a *human-friendly* means of identifying one or more nodes within [YAML](https://yaml.org/), [EYAML](https://github.com/voxpupuli/hiera-eyaml), or compatible data structures like [JSON](https://www.json.org/).  Emphasis is deliberately on *human-friendly*.  The idea here is to make it easy to find or change the data you need from the command-line or Python API.  In fact, multiple representations of YAML Paths are supported, enabling users to express paths in whatever way is most intuitive to them.

> **Wait... did you say JSON**?  Yes; any valid JSON is also valid YAML, so YAML Paths also work perfectly well against JSON data.

Perhaps the best way to explain just what a YAML Path is would be via a demonstration.  Consider this very small YAML data sample:

```yaml
---
aliases:
  - &valueOne value 1
  - &valueTwo value 2

hash: &sampleHash
  key1: *valueOne
  key2:
    subkey1: *valueTwo
    subkey2: value 3

array: &sampleArray
  - element 1
  - element 2
  - *valueTwo

combined:
  <<: *sampleHash
  array: *sampleArray
```

This example data demonstrates some of YAML's data merging capabilities while giving ample fodder for exploring YAML Paths.  For the following introductory examples, the YAML Paths will be demonstrated in alternating dot-notation and forward-slash-notation for contrast.

## Single Node Results

From the sample data, these YAML Paths each return a single result:

YAML Path          | Result
-------------------|--------
`aliases.0`          | value 1
`/aliases/0`         | value 1
`aliases[&valueOne]` | value 1
`/hash/key1`         | value 1
`&sampleHash.key1`   | value 1
`/combined/key1`     | value 1

> **Wait.. Why are all the Results the same "value 1"**?  To illustrate two things:  First, that YAML's native merging capabilities enable users to enforce the axiom, "One version of the truth.", within YAML data; all of those "value 1" results are ultimately coming from just one value which was reused over and over throughout the YAML file.  Second, that YAML Path easily facilities many ways to access each node.

Of course, there are other values within the YAML data, like:

YAML Path            | Result
---------------------|----------
`combined.array[0]`  | element 1
`/&sampleArray/1`    | element 2

... and so on.  In this form, these YAML Paths are "node descriptors"; they each describe just one node.  No matter how deeply nested a desired node is, users can intuitively express its YAML Path.

## Multiple Node Results

Users can also employ YAML Paths to query a YAML-compatible data structure for more than one node.  The sample data here isn't expansive enough to show all of YAML Path's search capabilities at once, but here are some teaser use-cases:

Use-Case                                                                           | YAML Path                    | Result
-----------------------------------------------------------------------------------|------------------------------|------------------------------
Show all elements of the sample Array that begin with "element".                   | `array[.^element]`           | element 1, element 2
Find the last element of the sample Array by its Anchor name in the combined Hash. | `/combined[&sampleArray]/-1` | value 2
Flatten the sample Hash, showing only its values (discard all keys).               | `hash[.!=""][.!=""]`         | value 1, value 2, value 3
Return only the second two elements of the sample Array.                           | `/array[1:3]`                | element 2, value 2

## More Examples

This project's [README.md](https://github.com/wwkimball/yamlpath/blob/master/README.md) file covers many examples of YAML Paths in their various representations.  This Wiki exists to dig even deeper into YAML Path examples.