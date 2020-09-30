1. [Introduction](#introduction)
1. [Merging All Elements Together](#merging-all-elements-together)
1. [Block RHS Elements](#block-rhs-elements)
1. [Overwrite LHS Arrays](#overwrite-lhs-arrays)
1. [Accept Only Unique Elements](#accept-only-unique-elements)

## Introduction

The `yaml-merge` command-line tool enables users to control how it merges Arrays (AKA Lists or Sequences).  This is different from merging [Arrays-of-Hashes, discussed elsewhere](yaml-merge-Array-of-Hash-Options).  By default, every Array element in the RHS document will be appended to LHS Arrays at the same location.  The available Array merge options include:

1. `all` (the default) is as described above; every element is appended from the RHS document to the LHS document.
1. `left` causes RHS Arrays to be ignored when an Array already exists at the same location within the LHS document.  RHS Arrays are retained only where there is no LHS Array at the same location.
1. `right` causes LHS Arrays to be entirely replaced by the RHS Array when an Array exists at the same location within both documents.  LHS Arrays are retained only where there is no RHS Array at the same location.
1. `unique` ignores RHS Array elements which already exist within the LHS Array, appending the rest.

Each of these options will be explored in the following sections.  All sections will use these two documents for their discussions:

File:  **LHS.yaml**

```yaml
---
strings:
  - one
  - two
integers:
  - 1
  - 2
lhs_exclusive:
  - true
```

File:  **RHS.yaml**

```yaml
---
strings:
  - two
  - three
integers:
  - 2
  - 3
rhs_exclusive:
  - true
```

## Merging All Elements Together

This is the default mode and ensures that every Array element from every merge document is retained, including duplicates.  When the two example documents are merged with `--arrays=all` or `-A all`, the resulting document becomes:

```yaml
---
strings:
  - one
  - two
  - two
  - three
integers:
  - 1
  - 2
  - 2
  - 3
lhs_exclusive:
  - true
rhs_exclusive:
  - true
```

## Block RHS Elements

Should you need to retain only LHS elements, blocking all RHS elements from Arrays at the same location within the YAML documents, use `--arrays=left` or `-A left`.  Doing so produces this result from the example documents:

```yaml
---
strings:
  - one
  - two
integers:
  - 1
  - 2
lhs_exclusive:
  - true
rhs_exclusive:
  - true
```

Notice that only the `rhs_exclusive` Array in **RHS.yaml** was retained from the RHS document.

## Overwrite LHS Arrays

Should you need to completely overwrite preexisting Array elements in the LHS document, retaining only LHS Arrays with no Arrays in the RHS document at the same locations, use `--arrays=right` or `-A right`.  Doing so produces this result from the example documents:

```yaml
---
strings:
  - two
  - three
integers:
  - 2
  - 3
lhs_exclusive:
  - true
rhs_exclusive:
  - true
```

Notice that the only Array from **LHS.yaml** to survive the merge was that in `lhs_exclusive`.

## Accept Only Unique Elements

When you need to merge only Array elements which do not already exist within the LHS Arrays, use `--arrays=unique` or `-A unique`.  Merging the example documents with this option yields:

```yaml
---
strings:
  - one
  - two
  - three
integers:
  - 1
  - 2
  - 3
lhs_exclusive:
  - true
rhs_exclusive:
  - true
```

Notice that all duplicate Array elements from the RHS document were discarded during the merge.
