The following are some standardized annotation tiers that are likely to be useful to a lot of projects and may be displayed specially.

# `meta`

Unit: all

| Feature | Type | Notes |
|---------|------|-------|
| `active` | `bool` | The unit has been confirmed as part of the text (as opposed to suggested or deleted) |
| `parent` | `ident` | The primary parent of this unit (not applicable to top-level units like documents or lexicon entries) |
| `next` | `ident` | Next unit (for types which are ordered and navigable) |
| `previous` | `ident` | Previous unit (for types which are ordered and navigable) |

This tier is for tracking the edit history of the unit as a whole.

# `text`

Unit: `sentence`, or any text unit

| Feature | Type | Notes |
|---------|------|-------|
| `original` | `str` | Raw text, such as transcribed from a document or written by a native speaker |
| `normalized` | `str` | Normalized text |
| `IPA/broad` | `str` | Broad transcription |
| `IPA/narrow` | `str` | Narrow transcription |

# `alignment`

Unit: any text unit

| Feature | Type | Notes |
|---------|------|-------|
| `start` | `int` | Index of character or timestamp where this unit begins |
| `end` | `int` | Index of character or timestamp where this unit ends |
| `startx`, `starty`, `endx`, `endy` | `int` | Bounding box for transcriptions of images |
| `index` | `int` | Sort key for units with the same span (e.g. multiple elided words at the same point) |

# `morphology`

Unit: `word`, `morpheme`

| Feature | Type | Notes |
|---------|------|-------|
| `form` | `str` | Surface form of the unit |
| `lemma` | `ident` | Link to lexicon entry for this unit |
| `gloss` | `str` | Gloss of this unit |

This should probably display features from the lexicon entry such as POS tags.

# `morphology/UD`

Unit: `word`

| Feature | Type | Notes |
|---------|------|-------|
| `UPOS` | `str` | Universal part-of-speech |
| `XPOS` | `str` | Project-specific part-of-speech |
| any UD feature | `str` | UD feature and value names are all CamelCase |

# `syntax/UD`

Unit: `word`

| Feature | Type | Notes |
|---------|------|-------|
| `head` | `ident` | Syntactic head of this word (TODO: is root just null for this?) |
| `relation` | `str` | Relation label |

# `constituency`

Unit: `phrase`

| Feature | Type | Notes |
|---------|------|-------|
| `head` | `ident` | Head word of the phrase |
| `type` | `str` | Category of the phrase |

# `coreference`

Unit: `coref-span`

| Feature | Type | Notes |
|---------|------|-------|
| `entity` | `ident` | Entity that this span refers to |
| `head` | `ident` | Head of the referring phrase |

# `syntax/UD-enhanced`

Unit: `enhanced-dependency`

| Feature | Type | Notes |
|---------|------|-------|
| `head` | `ident` | Head word of the relation |
| `dependent` | `ident` | Dependent word of the relation |
| `relation` | `str` | Relation label |
