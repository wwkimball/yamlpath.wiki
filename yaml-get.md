1. [Introduction](#introduction)
1. [Simple Uses](#simple-uses)

## Introduction

The `yaml-get` command-line tool queries YAML/JSON/compatible data, returning the results to STDOUT.  The input data can be read from a single file or STDIN (when using the `-` pseudo-file).  Results are printed one per line to simplify downstream parsing.  Complex results (Hashes and Arrays) are rendered as JSON so they can also be printed one result per line.  EYAML files can also be queried, returning decrypted results when the appropriate encryption keys are supplied.

Users instruct `yaml-get` where to find its results via the `--query` (`-p`) argument, which accepts a [YAML Path](Segments-of-a-YAML-Path).  Should there be any issues automatically inferring the segment notation (dot [.] versus forward-slash [/]) used for this argument, the `--pathsep` (`-t`) argument can be used to force the notation.

The following sections will explore some of the rudimentary and more interesting capabilities of this tool.

## Simple Uses

The simplest use of `yaml-get` is to retrieve a single Scalar (one number, a text phrase, or true/false) value.  Consider the following sample file:

```yaml
---
aliases:
  - &some_integer 5280
  - &some_float 3.14159265385
  - &some_string This is a (character-)string, also known as "text".
  - &some_boolean true

single_level_hash:
  concrete_key: With a concrete value.
  aliased_integer: *some_integer
  aliases_float: *some_float
  aliases_string: *some_string
  aliased_boolean: *some_boolean

deeply:
  nested:
    hash:
      - data
      - structure
    with:
      - 2.718281828
      - *some_float
  at:
    different:
      levels:  with
      various: data
    elements:
      including: aliases
      like: *some_boolean
      and: *some_string
```

This data uses YAML Anchors and Aliases to re-use certain data in multiple places, called "leaf nodes" or just "nodes".

(more to come)
