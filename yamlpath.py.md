1. [Introduction](#introduction)
1. [Public API](#public-api)

## Introduction

The [yamlpath.py file](https://github.com/wwkimball/yamlpath/blob/master/yamlpath/yamlpath.py) implements YAML Path parsing pursuant to the [YAML Path standard](https://github.com/wwkimball/yamlpath/wiki/Segments-of-a-YAML-Path).  YAML Paths can be compared to each other, queried for certain details, and modified in various ways.

The parsing of a YAML Path string is lazy; it is not performed until the segments of the YAML Path are queried.  This parsing occurs only once.

This class is found in the following name-space:  `yamlpath.YAMLPath`

## Public API

### Initialization

This class' constructor has the following signature and documentation:

```python
    def __init__(self, yaml_path: Union["YAMLPath", str, None] = "",
                 pathsep: PathSeperators = PathSeperators.AUTO) -> None:
        """
        Instantiate this class into an object.

        Parameters:
        1. yaml_path (Union["YAMLPath", str, None]) The YAML Path to parse or
           copy
        2. pathsep (PathSeperators) Forced YAML Path segment separator; set
           only when automatic inference fails

        Returns:  N/A

        Raises:  N/A
        """
```

A YAMLPath instance is initialized as follows:

* From a String:  `my_path = YAMLPath("some.yaml.path")`
* From another YAMLPath:  `path_copy = YAMLPath(my_path)`
* From nothing:  `null_path = YAMLPath(None)`

The optional `pathsep` positional argument is not required unless the parser infers the wrong segment separator, which is extremely rare and usually due to malformed or irregular YAML Paths, like a dot-separated path for which the first segment happens to start with an unescaped forward-slash.

### Supported Operators

Instances of YAMLPath support the following operators:

* `LHS == RHS`:  Indicate whether the left- and right-hand terms are the same path, _ignoring differences in their segment separator_
* `not LHS == RHS`:  Indicate whether the left- and right-hand terms are _not_ the same path, _ignoring differences in their segment separator_
* `+`: NON-MUTATING addition of a new -- pre-escaped -- segment to the LHS YAMLPath; the new YAMLPath is returned, as in: `new_yaml_path = LHS + pre_escaped_path_segment`; use `YAMLPath.escape_path_section(...)` to pre-escape the entire new segment or a user-controlled part (section) of it

### Properties

Instances of YAMLPath support the following properties:

* `original`: Access or mutate the _String representation_ of this YAMLPath; parsing of any new value will not occur until needed
* `seperator` [sic]: Access or mutate the path separator used whenever the YAML Path is "stringified" (usually for printing)
* `escaped`: (READ-ONLY) Access the parsed, processor-ready segments of the YAML Path
* `unescaped`: (READ-ONLY) Access the parsed, print-ready segments of the YAML Path

### Other Public Instance Methods

Instances of YAMLPath support these additional publicly-accessible methods:

* `append`: (MUTATING) Append a new, pre-escaped YAML Path segment to the present YAML Path, changing it in-place; use `YAMLPath.escape_path_section(...)` to pre-escape the entire new segment or a user-controlled part (section) of it
* `pop`: (MUTATING) Remove and access the last segment of the present YAML Path

### Public Static Methods

The YAMLPath class provides the following public static methods:

* `ensure_escaped`
* `escape_path_section`
* `strip_path_prefix`
