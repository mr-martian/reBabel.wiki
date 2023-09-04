# Request

```json
{
  "project": 12,
  "units": {
    "root": {
      "type": "sentence"
    },
    "V": {
      "type": "word",
      "layers": {
        "morphology/UD": {
          "UPOS": "VERB"
        }
      }
    },
    "N": {
      "type": "word",
      "layers": {
        "dependency/UD": {
          "head": "V",
          "relation": "nsubj"
        },
        "morphology/UD": {
          "UPOS": "NOUN"
        }
      }
    }
  },
  "conditions": [
    {
      "type": "order",
      "sequence": ["V", "N"]
    },
    {
      "type": "descendant",
      "parent": "root",
      "child": "N"
    },
    {
      "type": "descendant",
      "parent": "root",
      "child": "V"
    }
  ]
}
```

This is approximately equivalent to this GRew query:

```
pattern {
  V[upos=VERB];
  N[upos=NOUN];
  V -[nsubj]-> N;
  V << N;
}
```

# Response

```json
[
  {"root": "s110101", "N": "w1010101", "V": "w98324"},
  {"root": "s110101", "N": "w1010191", "V": "w98324"}
]
```
