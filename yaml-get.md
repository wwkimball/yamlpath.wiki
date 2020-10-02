1. [Introduction](#introduction)
1. [Simple Uses](#simple-uses)

## Introduction

The `yaml-get` command-line tool queries YAML/JSON/compatible data, returning the results to STDOUT.  The input data can be read from a single file or STDIN (when using the `-` pseudo-file).  Results are printed one per line to simplify downstream parsing.  Complex results (Hashes and Arrays) are rendered as JSON so they can also be printed one result per line.  EYAML files can also be queried, returning decrypted results when the appropriate encryption keys are supplied.

Users instruct `yaml-get` where to find its results via the `--query` (`-p`) argument, which accepts a [YAML Path](Segments-of-a-YAML-Path).  Should there be any issues automatically inferring the segment notation (dot [.] versus forward-slash [/]) used for this argument, the `--pathsep` (`-t`) argument can be used to force the notation.

The following sections will explore some of the rudimentary and more interesting capabilities of this tool.

## Simple Uses

(more to come)
