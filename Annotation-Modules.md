An annotation module is a program which receives one or more [[Annotation Layers]] as input and produces other layers as output.

## Module Specification (Draft)

```json
{
  "name": "apertium-grc-morph",
  "inputType": "word",
  "requiredInputs": ["text-norm"],
  "optionalInputs": [],
  "outputs": ["morph-feats", "morph-breakdown"],
  "languages": ["grc"],
  "command": [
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