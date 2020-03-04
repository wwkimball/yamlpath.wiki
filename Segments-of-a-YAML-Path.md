A YAML Path is comprised of segments.  Each segment indicates part of the navigation instructions through the source data.  Some segment types select a single precise node while others are capable of selecting more than one.  Most segment types move the internal pointer through the source data, adjusting the basis for the next segment.  YAML Path defines these segment types:

* [Anchors](https://github.com/wwkimball/yamlpath/wiki/Segment:-Anchors)
* [Array Elements](https://github.com/wwkimball/yamlpath/wiki/Segment:-Array-Elements)
* [Array Element Searches](https://github.com/wwkimball/yamlpath/wiki/Segment:-Array-Element-Searches)
* [Array Slices](https://github.com/wwkimball/yamlpath/wiki/Segment:-Array-Slices)
* [Collectors](https://github.com/wwkimball/yamlpath/wiki/Segment:-Collectors)
* [Hash Attribute Searches](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Attribute-Searches)
* [Hash Keys](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Keys)
* [Hash Slices](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Slices)
* [Pass-Through Selections for Arrays of Hashes](https://github.com/wwkimball/yamlpath/wiki/Segment:--Array-of-Hashes-Pass-Through-Selection)

# Illustration

Whether using dot- or forward-slash notation, every YAML Path is comprised of at least one navigation segment.  Whether fetching, changing, or creating new data, all YAML Paths serve the same purpose:  to indicate where within the data the requested operation is to be performed.  Take the following data for example:

```yaml
hash:
  scalar_value: data
  array_values:
    - element0
    - element1
    - element2
  array_of_hashes:
    - id: 0
      name: something
    - id: 1
      name: something else
```

To navigate to `element1` of the `array_values` key within the complex `hash` data structure, you'd need use the following YAML Path:  `hash.array_values[1]` (dot-notation) or `/hash/array_values[1]` (forward-slash notation).  Both of these forms of the YAML Path are comprised of 3 segments:

1. `hash`:  A [Hash Key](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Keys); in this case the data root is itself a Hash data structure with `hash` being one of its top-most keys.
2. `array_values`:  Another [Hash Key](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Keys); in this case it is a child key of the parent `hash`.
3. `[1]`:  An [Array Element Index](https://github.com/wwkimball/yamlpath/wiki/Segment:-Array-Elements); in this case selecting the *second* element of the array, because Arrays use 0-based indexing (the *first* element of every array it always at index 0).