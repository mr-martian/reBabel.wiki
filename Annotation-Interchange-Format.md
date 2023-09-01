This page describes a draft JSON format for passing data between [[Annotation Modules]] which do not have a more appropriate format in common between them.

A custom format is necessary because existing formats for representing annotation data are either not extensible or are not able to store ambiguous values (which are necessary for storing suggestions from [[Annotation Modules]]). However, it is likely that many modules will be significantly simpler if they can receive the N most likely combinations separately rather than the full internal representation with all options.

## Example

```json
{
  "type": "sentence",
  "id": "s0001",
  "layers": {
    "audioSegmentation": {
      "startTime": 1007,
      "endTime": 7054,
      "_validated": true
    },
    "transcription": {
      "text": "ðɪs ɪz æn ɛksæmpl",
      "_validated": true
    },
    "text-norm": {
      "text": "This is an example.",
      "_validated": true
    }
  },
  "units": [
    {
      "type": "word",
      "id": "s0001w001",
      "layers": {
        "text-norm": {
          "text": "This",
          "_validated": true
        },
        "morphology": {
          "lemma": "this",
          "_choices": [
            {
              "UPOS": "DET",
              "apertium-pos": "det",
              "apertium-tags": "<dem><sg>",
              "PronType": "Dem",
              "Number": "Sing",
              "_probability": 0.01
            },
            {
              "UPOS": "PRON",
              "apertium-pos": "prn",
              "apertium-tags": "<dem><mf><sg>",
              "PronType": "Dem",
              "Number": "Sing",
              "_probability": 0.93
            },
            {
              "UPOS": "PRON",
              "apertium-pos": "prn",
              "apertium-tags": "<rel><an><mf><sp>",
              "PronType": "Rel",
              "Number": [
                {
                  "_value": "Sing",
                  "_probability": 0.82
                },
                {
                  "_value": "Plur",
                  "_probability": 0.18
                }
              ],
              "_probability": 0.06
            }
          ],
          "_validated": false
        },
      }
    },
    {
      "type": "word",
      "id": "s0001w002",
      "layers": {
        "text-norm": {
          "text": "is",
          "_validated": true
        },
        "morphology": {
          "lemma": "be",
          "UPOS": "AUX",
          "apertium-pos": "vbser",
          "apertium-tags": "<pres><p3><sg>",
          "Tense": "Pres",
          "Person": "3",
          "Number": "Sing",
          "_validated": false
        }
      }
    },
    {
      "type": "word",
      "id": "s0001w003",
      "layers": {
        "text-norm": {
          "text": "an",
          "_validated": true
        },
        "morphology": {
          "lemma": "a",
          "apertium-pos": "det",
          "apertium-tags": "<ind><sg>",
          "UPOS": "DET",
          "PronType": "Ind",
          "Number": "Sing",
          "_validated": false
        }
      }
    },
    {
      "type": "word",
      "id": "s0001w004",
      "layers": {
        "text-norm": {
          "text": "example",
          "SpaceAfter": false,
          "_validated": true
        },
        "morphology": {
          "lemma": "example",
          "apertium-pos": "n",
          "apertium-tags": "<sg>",
          "UPOS": "NOUN",
          "Number": "Sing",
          "_validated": false
        }
      }
    },
    {
      "type": "word",
      "id": "s0001w005",
      "layers": {
        "text-norm": {
          "text": ".",
          "_validated": true
        },
        "morphology": {
          "lemma": ".",
          "UPOS": "PUNCT",
          "apertium-pos": "sent",
          "_validated": false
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
          "phraseType": "NP",
          "Definite": "Ind",
          "head": "s0001w004",
          "_validated": true
        },
        "coreference": {
          "entity": "e107",
          "_validated": false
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

### Feature Set

All keys not starting with an underscore are the names of features defined by this annotation layer. If the value of a feature is an array, then an [[Annotation Module|Annotation Modules]] has returned multiple options to be selected between. The values of this array can either be strings, if the options are unweighted, or objects of the form `{"_value": "Singular", "_probability": 0.27}`.

| Key | Values | Notes |
| --- | ------ | ----- |
| `"_validated"` | bool | Whether this set of features has been verified by a human annotator |
| `"_choices"` | array of feature sets | In cases of ambiguity where the values of multiple features depend on each other |

```json
{
  "lemma": "this",
  "_choices": [
    {
      "UPOS": "DET",
      "PronType": "Dem",
      "Number": "Sing",
      "_probability": 0.01
    },
    {
      "UPOS": "PRON",
      "PronType": "Dem",
      "Number": "Sing",
      "_probability": 0.93
    },
    {
      "UPOS": "PRON",
      "PronType": "Rel",
      "Number": [
        {
          "_value": "Sing",
          "_probability": 0.82
        },
        {
          "_value": "Plur",
          "_probability": 0.18
        }
      ],
      "_probability": 0.06
    }
  ],
  "_validated": false
}
```

### Feature Set (Alternate)

We could instead not attempt to record the relationships between suggested features and let that instead be taken care of by immediately sending selections to the appropriate annotation modules and updating the suggestions.

Each key in the feature set would have for a value an array containing the edit history of that feature. The objects in the array would have the following structure:

| Key | Values | Notes |
| --- | ------ | ----- |
| `"user"` | string | The identifier of the annotator who set/validated this feature or `null` if it is a suggestion |
| `"value"` | string | The selected value - conflicts with `"choices"` |
| `"date"` | a timestamp (format TBD) | When this value was set |
| `"choices"` | array of objects | The suggested values. Each object in the array has the keys `"value"` (a string) and `"probability"` (a float) - conflicts with `"value"` |

```json
{
  "lemma": [
    {
      "value": "this",
      "user": "daniel",
      "date": "2023-09-01 10:32:57"
    },
  ],
  "UPOS": [
    {
      "user": null,
      "choices": [
        {
          "value": "DET",
          "probability": 0.01
        },
        {
          "value": "PRON",
          "probability": 0.99
        }
      ]
    }
  ],
  "PronType": [
    {
      "user": null,
      "choices": [
        {
          "value": "Dem",
          "probability": 0.94
        },
        {
          "value": "Rel",
          "probability": 0.06
        }
      ]
    }
  ],
  "Number": [
    {
      "user": null,
      "choices": [
        {
          "value": "Sing",
          "probability": 0.99
        },
        {
          "value": "Plur",
          "probability": 0.01
        }
      ]
    }
  ]
}
```

# Questions
- How can we represent tokenization ambiguities?
  - something similar to `"_choices"`?
  - maybe only have certain tiers (configurable) that get suggested when the tokenization is unverified?
- Should the `"feature": ["value1", "value2"]` syntax be changed to allow for cases where a list of values is the correct datatype? (enhanced dependencies)
- Should feature bundles have a value to specify who validated them?
- Should validation status be per-feature rather than per-group to support partial validation?
- Should there be tracking of revisions or should that be done with something like git?
- Is it more important for the representation to be uniform or compact? (like, specifying validation status on the largest subset possible to avoid repetition vs having it in the same place always)
- Would it be worth the simplification to simply not represent the relationships between suggested features?
- Should units additionally have `"links"` or `"arcs"` for annotations that are pairs of nodes (like dependency edges)?
  - This would eliminate the only case I'm aware of that requires multiple values in a single annotation (UD enhanced deps)