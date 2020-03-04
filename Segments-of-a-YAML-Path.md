A YAML Path is comprised of segments.  Each segment indicates part of the navigation instructions through the source data.  Some segment types select a single precise node while others are capable of selecting more than one.  Most segment types move the internal pointer through the source data, adjusting the basis for the next segment.  YAML Path understands these segment types:

* [Anchors](https://github.com/wwkimball/yamlpath/wiki/Segment:-Anchors)
* [Array Elements](https://github.com/wwkimball/yamlpath/wiki/Segment:-Array-Elements)
* [Array Element Searches](https://github.com/wwkimball/yamlpath/wiki/Segment:-Array-Element-Searches)
* [Array Slices](https://github.com/wwkimball/yamlpath/wiki/Segment:-Array-Slices)
* [Collectors](https://github.com/wwkimball/yamlpath/wiki/Segment:-Collectors)
* [Hash Attribute Searches](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Attribute-Searches)
* [Hash Keys](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Keys)
* [Hash Slices](https://github.com/wwkimball/yamlpath/wiki/Segment:-Hash-Slices)
* [Pass-Through Selections for Arrays of Hashes](https://github.com/wwkimball/yamlpath/wiki/Segment:--Array-of-Hashes-Pass-Through-Selection)
