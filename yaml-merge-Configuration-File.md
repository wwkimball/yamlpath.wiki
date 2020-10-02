1. [Introduction](#introduction)

This document is part of the body of knowledge about [[yaml-merge]], one of the reference [command-line tools provided by the YAML Path project](https://github.com/wwkimball/yamlpath/wiki/Command-Line-(CLI)-Tools).

## Introduction

The `yaml-merge` command-line tool accepts configuration in the form of command-line arguments and an INI-style configuration file.  Users instruct `yaml-merge` to read from their configuration file via the `--config` or `-c` command-line argument.

A configuration file for the `yaml-merge` command looks for three sections:

1. `[defaults]` controls overarching (default) modes for the various merge categories.
1. `[rules]` specifies YAML Paths and the merge mode to be applied to that node and its child nodes (unless overridden by another rule).
1. `[keys]` defines identity key fields for Arrays-of-Hashes (AoHs) within the merge data.

These sections are discussed with examples on the pages for each of the various types of data entities which `yaml-merge` handles:

* [Arrays](https://github.com/wwkimball/yamlpath/wiki/yaml-merge-Array-Options#configuration-file-options)
* [Hashes](https://github.com/wwkimball/yamlpath/wiki/yaml-merge-Hash-Options#configuration-file-options)
* [Arrays-of-Hashes](https://github.com/wwkimball/yamlpath/wiki/yaml-merge-Array-of-Hash-Options#configuration-file-options)
* [Anchors](https://github.com/wwkimball/yamlpath/wiki/yaml-merge-Anchor-Options#configuration-file-options)
