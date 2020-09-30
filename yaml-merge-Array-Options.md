1. [Introduction](#introduction)

## Introduction

The `yaml-merge` command-line tool enables users to control how it merges Arrays (AKA Lists or Sequences).  This is different from merging [Arrays-of-Hashes, discussed elsewhere](yaml-merge-Array-of-Hash-Options).  By default, every Array element in the RHS document will be appended to LHS Arrays at the same location.  The available Array merge options include:

1. `all` (the default) is as described above; every element is appended from the RHS document to the LHS document.
1. `left` causes RHS Arrays to be ignored when an Array already exists at the same location within the LHS document.  RHS Arrays are retained only where there is no LHS Array at the same location.
1. `right` causes LHS Arrays to be entirely replaced by the RHS Array when an Array exists at the same location within both documents.  LHS Arrays are retained only where there is no RHS Array at the same location.
1. `unique` ignores RHS Array elements which already exist within the LHS Array, appending the rest.

Each of these options will be explored in the following sections.
