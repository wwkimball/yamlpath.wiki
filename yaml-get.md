1. [Introduction](#introduction)
1. [Reading Scalar Data Into Shell Scripts](#reading-scalar-data-into-shell-scripts)
    1. [Scalar Hash Properties](#scalar-hash-properties)
    1. [Scalar Array Elements](#scalar-array-elements)
    1. [Scalar Array-of-Hash (Object) Properties](#scalar-array-of-hash-object-properties)

## Introduction

The `yaml-get` command-line tool queries YAML/JSON/compatible data, returning the results to STDOUT.  The input data can be read from a single file or STDIN (when using the `-` pseudo-file).  Results are printed one per line to simplify downstream parsing.  Complex results (Hashes and Arrays) are rendered as JSON so they can also be printed one result per line.  EYAML files can also be queried, returning decrypted results when the appropriate encryption keys are supplied.

Users instruct `yaml-get` where to find its results via the `--query` (`-p`) argument, which accepts a [YAML Path](Segments-of-a-YAML-Path).  Should there be any issues automatically inferring the segment notation (dot [.] versus forward-slash [/]) used for this argument, the `--pathsep` (`-t`) argument can be used to force the notation.

Data access using YAML Paths via `yaml-get` is already well covered in the various discussions about [[Segments-of-a-YAML-Path]] and will not be repeated here.  Rather, this page will present some tasks which can be solved by using `yaml-get` and in some cases, in concert with other YAML Path tools.

## Reading Scalar Data Into Shell Scripts

Scalar data is any single, simple piece of data like a number, string (text), or boolean (true/false).  In the simplest case, you want to read just one such piece of data from a YAML/JSON/EYAML/compatible file into your shell script.  The following sections explore gathering a single Scalar value from different kinds of YAML data structures.

### Scalar Hash Properties

Take for example this data file:

File:  **get1.yaml**

```yaml
this:
  is:
    a:
      hash: data
    structure: with
  several: levels
```

Suppose you're after whatever data is at `this.several` (also `/this/several`):

```shell
#!/bin/bash
# Read the Scalar value into a variable your script can use
thisSeveral=$(yaml-get --query=this.several get1.yaml)

# Do something with the value
echo "Got:  ${thisSeveral}"
```

This prints:  `Got:  levels`.

### Scalar Array Elements

In some cases, the Scalar you want is exactly one element of an Array.

File:  **get2.yaml**

```yaml
another:
  hash:
    - with
    - its
    - own
  child:
    - nodes
    - and
    - data
```

Should you need the second entry of the Array at `/another/child` in your script, you would first remember that the first index of an Array is `0` (not `1`) and then write something like:

```shell
#!/bin/bash
# Read the Scalar value into a variable your script can use
thisSeveral=$(yaml-get --query=/another/child[1] get2.yaml)

# Do something with the value
echo "Got:  ${thisSeveral}"
```

This prints `Got:  and`.

What if you need the *last* array element and don't know how many elements there are?  `yaml-get` permits using a negative index to draw from the end of an Array with `-1` being the last element (because `-0` is not different from `0`), `-2` being the second-to-last, and so on.

### Scalar Array-of-Hash (Object) Properties

The data is sometimes comprised of an Array-of-Hashes (AKA:  Array of Objects) and you won't always know precisely where in the Array the desired Hash is.  With the immensely powerful YAML Path syntax, these cases are trivial for `yaml-get` to solve.  Suppose you have this data:

File:  **get3.yaml**

```yaml
connections:
  database:
    - name: oltp
      host: oltp.domain1.tld
      port: 5280
      user: ENC[A1B2C3D4E5F67890]
      pass: ENC[ABCDEF0123456789]
    - name: reports
      host: reports.domain1.tld
      port: 5280
      user: ENC[0A1B2C3D4E5F6789]
      pass: ENC[0123456789ABCDEF]
    - name: consumer-db
      host: consumer1.domain2.tld
      port: 5280
      user: ENC[FEDCBA9876543210]
      pass: ENC[DEF0123ABD456789]
```

Note that because this example file holds secrets, is an EYAML file.  All of the values encrypted with `ENC[...some hex...]` cannot be read without the correct encryption key.  The `yaml-get` tool fully understands EYAML encryption but needs the key to decrypt the value for your shell script.  Any attempt to access the value without the key will result in an error like, "`CRITICAL:  Unable to decrypt value!  Please verify you are using the correct old EYAML keys and the value is not corrupt:  ENC[0A1B2C3D4E5F6789]`".  Setting up and using EYAML encryption keys to protect secrets in YAML files is beyond the scope of this tutorial, so please research EYAML should you be interested in this extremely useful technology.  For now, assume the correct keys are in use and are accessible to `yaml-get` in the expected default location.

A trivial query for a shell script might be, "What is the user-name for the reports database connection?"  We could answer it like this:

```shell
#!/bin/bash
# Get the decrypted value from the YAML file
reportsUser=$(yaml-get --query=connections.database[name=reports].user get3.yaml)

# Use the value
some-db-client --user="$reportsUser" --other-params --etc
```

Note that using YAML Path enabled us to *search* the database connections for one with a known name (`name=reports`).  YAML Path empowers many other ways to search for a value, like when you don't actually know the full name or need to use a RegEx to find it.  You can even search against a property other than `name` in the same ways.

What if we needed a more complex answer like, "List the names of all database connections with host-names outside of domain1.tld."  Try this:

```shell
#!/bin/bash
# We are expecting 0-N results, so gather them into an Array
externalHosts=($(yaml-get --query='/connections/database[!host$domain1.tld]/name' get3.yaml))

# List out the matches
if [ 0 -eq "${#externalHosts[@]}" ]; then
    echo "No external database connections."
else
    for connectionName in "${externalHosts[@]}"; do
        echo "External database connection name:  ${connectionName}"
    done
fi
```

With the example data, this script writes out:

```text
External database connection name:  consumer-db
```
