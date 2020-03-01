# Segment: Array Element Selection

When your YAML data contains an array, select an element via its 0-based element index.  There are two forms of this type of segment selector:

* When using dot notation, an element selector is the element index number wrapped in square brackets:  `[0]`
* When using forward-slash notation, an element selector is the bare element index number:  `/0`

For example:

```yaml
- element0
- element1
- element2
- element...
- elementN
```

Select `elementN` using this YAML Path:  `[4]` or `/4`

## Unlimited Depth

No matter how deeply nested your data is, YAML Path can find the data you need.  For example:

```yaml
-
-
  -
    - 
    -
    -
      - elementN
```

To select `elementN` from this data, use this YAML Path:  `[1][0][2][0]` or `/1/0/2/0`
