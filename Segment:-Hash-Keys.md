When your YAML data contains a Hash data structure, use the Hash Keys as named identifiers to select them.  For example:

```yaml
some_hash_name:
  child: value
  child2: value2
  childN: valueN
```

To select `value2` from this data, use this YAML Path:  `some_hash_name.child2` or `/some_hash_name/child2`.

# Unlimited Depth

No matter how deeply nested your Hash data is, YAML Path can find the data you need.  For example:

```yaml
a_hash:
  with:
    any:
      depth:
        of:
          child:
            nodes: some_value
```

To select `some_value` from this YAML data, use this YAML Path: `a_hash.with.any.depth.of.child.nodes` or `/a_hash/with/any/depth/of/child/nodes`

# Demarcation Within Key Name

Users may sometimes encounter YAML with weird characters within key names.  For example, a user may prefer to use dot-notation for YAML Paths but suddenly encounter Hash keys with dots in their names.  YAML Path solves this situation by permitting String demarcation symbols in key names.

```yaml
some_hash:
  a.child.with.dotted.key.1: value1
  a.child.with.dotted.key.2: value2
  a.child.with.dotted.key.N: valueN
```

When you want to access `value2`, YAML Path permits these forms (note that forward-slash notation obviates the need for String demarcation on these particular dotted keys):

* some_hash."a.child.with.dotted.key.2"
* some_hash.'a.child.with.dotted.key.2'
* /some_hash/a.child.with.dotted.key.2

For the same key, if you forget to demarcate it properly, YAML Path will expect the YAML data to be structured like this:

```yaml
some_hash:
  a:
    child:
      with:
        dotted:
          key:
            -
            -
            - value1
```