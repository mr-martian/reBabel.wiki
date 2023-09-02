This page describes a draft JSON format for passing data between [[Annotation Modules]] which do not have a more appropriate format in common between them.

A custom format is necessary because existing formats for representing annotation data are either not extensible or are not able to store ambiguous values (which are necessary for storing suggestions from [[Annotation Modules]]).

## Example

```json
{
  "type": "sentence",
  "id": "s0001",
  "start": 1007,
  "end": 7054,
  "layers": {
    "transcription/phon": {
      "broad": [
        {
          "value": "ðɪs ɪz æn ɛksæmpl",
          "date": "2023-07-19 14:27:12",
          "user": "daniel"
        },
        {
          "value": "ðɪs ɪz æn ɛgzæmpl",
          "date": "2023-07-21 08:34:57",
          "user": "alex"
        }
      ]
    },
    "transcription/ortho": {
      "raw": [
        {
          "value": "this is an exampel",
          "date": "2023-07-19 12:34:56",
          "user": "import-script"
        }
      ],
      "normalized": [
        {
          "value": "This is an example.",
          "date": "2023-07-19 14:25:09",
          "user": "daniel"
        }
      ]
    }
  },
  "units": [
    {
      "type": "word",
      "id": "s0001w001",
      "layers": {
        "transcription/ortho": {
          "normalized": [
            {"value": "This", "date": "2023-07-19 14:25:09", "user": "daniel"}
          ]
        },
        "morphology/Apertium": {
          "pos": [
            {
              "user": null,
              "choices": [
                {"value": "det", "probability": 0.13},
                {"value": "prn", "probability": 0.87}
              ]
            }
          ],
          "tags": [
            {
              "user": null,
              "choices": [
                {"value": "<dem><sg>", "probability": 0.13},
                {"value": "<dem><mf><sg>", "probability": 0.52},
                {"value": "<rel><an><mf><sp>", "probability": 0.35},
              ]
            }
          ]
        },
        "morphology/UD": {
          "lemma": [
            {"value": "this", "date": "2023-07-19 14:25:09", "user": "daniel"}
          ],
          "UPOS": [
            {
              "user": null,
              "choices": [
                {"value": "DET", "probability": 0.13},
                {"value": "PRON", "probability": 0.87}
              ]
            }
          ],
          "PronType": [
            {
              "user": null,
              "choices": [
                {"value": "Dem", "probability": 0.63},
                {"value": "Rel", "probability": 0.37}
              ]
            }
          ],
          "Number": [
            {
              "user": null,
              "choices": [
                {"value": "Sing", "probability": 0.95},
                {"value": "Plur", "probability": 0.05}
              ]
            }
          ]
        },
      },
      "conflicts": [
        [
          {"layer": "morphology/UD", "feature": "UPOS", "value": "DET"},
          {"layer": "morphology/UD", "feature": "PronType", "value": "Rel"}
        ]
      ]
    },
    {
      "type": "word",
      "id": "s0001w002",
      "layers": {
        "transcription/ortho": {
          "normalized": [
            {"value": "is", "date": "2023-07-19 14:25:09", "user": "daniel"}
          ]
        },
        "morphology/Apertium": {
          "pos": [{"user": null, "value": "vbser"}],
          "tags": [{"user": null, "value": "<pres><p3><sg>"}]
        },
        "morphology/UD": {
          "lemma": [{"user": null, "value": "be"}],
          "UPOS": [{"user": null, "value": "AUX"}],
          "Tense": [{"user": null, "value": "Pres"}],
          "Person": [{"user": null, "value": "3"}],
          "Number": [{"user": null, "value": "Sing"}]
        }
      }
    },
    {
      "type": "word",
      "id": "s0001w003",
      "layers": {
        "transcription/ortho": {
          "normalized": [
            {"value": "an", "date": "2023-07-19 14:25:09", "user": "daniel"}
          ]
        },
        "morphology/Apertium": {
          "pos": [{"user": null, "value": "det"}],
          "tags": [{"user": null, "value": "<ind><sg>"}]
        },
        "morphology/UD": {
          "lemma": [{"user": null, "value": "a"}],
          "UPOS": [{"user": null, "value": "DET"}],
          "PronType": [{"user": null, "value": "Ind"}],
          "Number": [{"user": null, "value": "Sing"}]
        }
      }
    },
    {
      "type": "word",
      "id": "s0001w004",
      "layers": {
        "transcription/ortho": {
          "normalized": [
            {"value": "example", "date": "2023-07-19 14:25:09", "user": "daniel"}
          ],
          "SpaceAfter": [
            {"value": false, "date": "2023-07-19 14:25:09", "user": "daniel"}
          ]
        },
        "morphology/Apertium": {
          "pos": [{"user": null, "value": "n"}],
          "tags": [{"user": null, "value": "<sg>"}]
        },
        "morphology/UD": {
          "lemma": [{"user": null, "value": "example"}],
          "UPOS": [{"user": null, "value": "NOUN"}],
          "Number": [{"user": null, "value": "Sing"}]
        }
      }
    },
    {
      "type": "word",
      "id": "s0001w005",
      "layers": {
        "transcription/ortho": {
          "normalized": [
            {"value": ".", "date": "2023-07-19 14:25:09", "user": "daniel"}
          ]
        },
        "morphology/Apertium": {
          "pos": [{"user": null, "value": "sent"}]
        },
        "morphology/UD": {
          "lemma": [{"user": null, "value": "."}],
          "UPOS": [{"user": null, "value": "PUNCT"}]
        }
      }
    }
  ],
  "groups": [
    {
      "type": "phrase",
      "id": "s0001c001",
      "components": ["s0001w003", "s0001w004"],
      "layers": {
        "constituency": {
          "phraseType": [
            {"value": "NP", "date": "2023-07-21 08:35:51", "user": "alex"}
          ],
          "Definite": [
            {"value": "Ind", "date": "2023-07-21 08:35:51", "user": "alex"}
          ],
          "head": [
            {"value": "s0001w004", "date": "2023-07-21 08:35:51", "user": "alex"}
          ]
        },
        "coreference": {
          "entity": [{"user": null, "value": "e107"}]
        }
      }
    }
  ]
}
```

## Object Types

### Linguistic Unit

| Key | Values | Notes |
| --- | ------ | ----- |
| `"type"` | `"sentence"`, `"word"`, `"morpheme"`, `"phrase"`, etc. | A standardized (though in principle extensible) identifier of what type of linguistic unit this is |
| `"id"` | any string | A unique identifier for this unit |
| `"layers"` | object | The keys are annotation layer identifiers and the values are feature sets |
| `"units"` | array of linguistic units | Sequential sub-units of this unit, such as words in a sentence or morphemes in a word |
| `"groups"` | array of linguistic units | Sub-units of this unit which are composed of collections of other sub-units, such as phrases, clauses, coreference spans, or multi-word tokens |
| `"components"` | array of ids | The ids of the units which comprise this one. This is required for units which appear in `"groups"`. |
| `"conflicts"` | array of arrays of conflict specifiers | Sets of suggested annotations which cannot be chosen together |
| `"start"`, `"end"` | integers | Range of text or audio which a unit corresponds to. Overlapping units are implicitly included in `"conflicts"` unless they specify `"index"`. |
| `"index"` | integer | Key for ordering units with the same `"start"` and `"end"` (such as when multiple elided nodes occur at the same point) |
| `"added"`, `"removed"` | dates | When this unit was created or deleted |
| `"added_by"`, `"removed_by"` | usernames | Who created or deleted this unit |

### Feature Set

A feature set is an object where each key names a feature and each value is an array of objects with the following structure:

| Key | Values | Notes |
| --- | ------ | ----- |
| `"user"` | string | The identifier of the annotator who set/validated this feature or `null` if it is a suggestion |
| `"value"` | value type | The selected value - conflicts with `"choices"` |
| `"date"` | a timestamp (`"%Y-%m-%d %H:%M:%S"`) | When this value was set |
| `"choices"` | array of objects | The suggested values - conflicts with `"value"`. Each object in the array has the keys `"value"` and `"probability"` (a float) |

The sequence of objects represents the edit history of the field. [[Annotation Modules]] can be set to receive a reduced form where the array of objects is reduced to the most recent value.

The value type of each field is determined on the project level and can be one of the following:
- integer
- bool
- string (arbitrary text)
- string (choice from a list)
- string (identifier of another unit)

### Conflict Specifier

There are two general forms a conflict specifier can take. The first is a feature specifier.

```json
[
  {"layer": "morphology/UD", "feature": "UPOS", "value": "DET"},
  {"layer": "morphology/UD", "feature": "PronType", "value": "Rel"}
]
```

This specifies that the current unit cannot have both `UPOS=DET` and `PronType=Rel` at the same time.

The second is the unit specifier.

```json
[
  {"id": "w0001a"},
  {"id": "w0001b"}
]
```

This indicates that `"w0001a"` and `"w0001b"` cannot both be sub-units of the current unit and at least one of them must be deleted.

## Reduced Form

The full form as described above will typically be sent to the user interface. However, most of this information is useless to [[Annotation Modules]], which can thus accept a reduced form, which primarily removes the edit history and usernames.

In the reduced form, deleted units are excluded and feature sets are direct key-value pairs rather than having keys and arrays of values and dates and usernames.

# Questions
- Should only certain tiers (configurable) get suggested when the tokenization is unverified?
- Should the reduced form send probability distributions for suggested features or just the most likely value?
- Should units additionally have `"links"` or `"arcs"` for annotations that are pairs of nodes (like dependency edges)?
  - This would eliminate the only case I'm aware of that requires multiple values in a single annotation (UD enhanced deps)
  - but `"groups"` and identifier fields together cover this, I think
- Note: We could add something like `"subunits"` and way for a unit to be a reference to one somewhere else so that tokenization ambiguities don't resulting in duplicating child units, but tokenization is generally one of the first things to be decided on, so this would probably introduce far too much complexity for the amount of space it would save.