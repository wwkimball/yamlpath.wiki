1. [Introduction](#introduction)
1. [Merging All Records Together](#merging-all-records-together)
1. [Configuration File Options](#configuration-file-options)
    1. [Configuration File Section: defaults](#configuration-file-section-defaults)
    1. [Configuration File Section: rules](#configuration-file-section-rules)

This document is part of the body of knowledge about [[yaml-merge]], one of the reference [command-line tools provided by the YAML Path project](https://github.com/wwkimball/yamlpath/wiki/Command-Line-(CLI)-Tools).

## Introduction

The `yaml-merge` command-line tool enables users to control how it merges Arrays-of-Hashes (AoH).  This is different from merging [regular Arrays, discussed elsewhere](yaml-merge-Array-Options).  By default, every Hash element of the RHS document's Array will be appended to the LHS AoH at the same location.  The available Array merge options include:

1. `all` (the default) is as described above; every Hash element is appended from the RHS document to the LHS document.
1. `deep` treats all Hashes as records with a mandatory identity key, deeply merging records with matching identity keys and simply appending the remainder from the RHS document to the LHS document.
1. `left` causes RHS AoHs to be ignored when an AoH already exists at the same location within the LHS document.  RHS AoHs are retained only where there is no LHS AoH at the same location.
1. `right` causes LHS AoHs to be entirely replaced by the RHS AoH when an AoH exists at the same location within both documents.  LHS AoHs are retained only where there is no RHS AoH at the same location.
1. `unique` ignores RHS AoH elements which already exist -- in their entirety -- within the LHS AoH, appending the rest.  There is no identity key comparison for this mode; rather, each entire RHS Hash is compared for an LHS equivalent.

Each of these options will be explored in the following sections.  All sections will use these two documents for their discussions:

File:  **LHS.yaml**

```yaml
---
baubles:
  - name: Doohickey
    sku: 0-000-1
    price: 4.75
    weight: 2.7g
  - name: Doodad
    sku: 0-000-2
    price: 10.5
    weight: 5g
  - name: Oddball
    sku: 0-000-3
    price: 25.99
    weight: 25kg
```

File:  **RHS.yaml**

```yaml
---
baubles:
  - name: Fob
    sku: 0-000-4
    price: 0.99
    weight: 18mg
  - name: Doohickey
    price: 10.5
  - name: Oddball
    sku: 0-000-3
    description: This ball is odd
```

## Merging All Records Together

This is the default mode and ensures that every AoH element from every merge document is retained, including duplicates. No effort is made to identify or use an identity key.  When the two example documents are merged with `--aoh=all` or `-O all`, the resulting document becomes:

```yaml
---
baubles:
  - name: Doohickey
    sku: 0-000-1
    price: 4.75
    weight: 2.7g
  - name: Doodad
    sku: 0-000-2
    price: 10.5
    weight: 5g
  - name: Oddball
    sku: 0-000-3
    price: 25.99
    weight: 25kg
  - name: Fob
    sku: 0-000-4
    price: 0.99
    weight: 18mg
  - name: Doohickey
    price: 10.5
  - name: Oddball
    sku: 0-000-3
    description: This ball is odd
```

For this particular data-set, this merge mode isn't especially helpful.  However, it would be perfect for a data-set which comprised AoH elements such that duplicates are desired.

(more to come)