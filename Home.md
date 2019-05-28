# YAML Path

[The README file](https://github.com/wwkimball/yamlpath/blob/master/README.md) touches on all of the major aspects of this YAML Path project.  This Wiki provides a deeper dive into some of them.  We'll start with a restatement of just what YAML Path is.

## What is a YAML Path?

A **YAML Path** is a *human-friendly* means of identifying or searching for one *or more* nodes within [YAML](https://yaml.org/), [EYAML](https://github.com/voxpupuli/hiera-eyaml), or compatible data structures like [JSON](https://www.json.org/).  The core idea here is to make it *easy* to find or change the data users need from the command-line, other text input, or Python API.  In fact, multiple representations of YAML Paths are supported, enabling users to express paths in whatever way is most intuitive to them.

> **Wait... did you say JSON**?  Yes; any valid JSON is also valid YAML, so YAML Paths also work perfectly well against JSON data.

