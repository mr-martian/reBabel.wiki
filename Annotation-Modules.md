An annotation module is a program which receives one or more [[Annotation Layers]] as input and produces other layers as output.

A module must provide a command or HTTP API endpoint which predicts features and may additionally provide a command or endpoint which reads corrections to its prior predictions. These interfaces may support multiple input formats, but must support the [[Annotation Interchange Format]].

## Module Specification (Draft)

```json
{
  "name": "apertium-grc-morph",
  "inputType": "word",
  "requiredInputs": ["text-norm"],
  "optionalInputs": [],
  "outputs": ["morph-feats", "morph-breakdown"],
  "languages": ["grc"],
  "predict": [
    {
      "method": "shell",
      "command": "apertium grc-disam",
      "formats": ["apertium"]
    },
    {
      "method": "http",
      "link": "localhost:8000/analyze",
      "formats": ["apertium", "json"]
    }
  ]
}
```