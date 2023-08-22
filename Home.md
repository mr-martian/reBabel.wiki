# Goal

For non-linguists: Read texts in such a way as to benefit the next reader.

For linguists: Provide a uniform interface for editing all types of linguistic along with a simple mechanism to incorporate suggestions from external tools.

# General Structure

The interface will present the original form of the text or utterance, whether that be text, audio, video, or an image. This will be accompanied by various layers of annotations. The exact set of layers will be fully customizable, with some standardized ones being listed in [[Annotation Layers]].

There will be extensive support for automated suggestion of annotation values by external tools, as well as for passing corrections back to those tools so that models and rulesets can be automatically updated. See [[Annotation Modules]] for more details.

<!-- TODO: Authorship and collaboration are good things to have support for, but the following still assumes a single centralized server - rewrite and reincorporate -->
<!-- For each layer, if a manually-annotated version is available it will be displayed, otherwise the best guess of an automated system will be displayed (and marked as such). The user will, in either case, have the option to submit corrections or fork the annotation layer. If they submit corrections, these will be reviewed by the maintainer of that layer. If they fork, this will create a new copy of that layer of which they are the maintainer. Corrections to machine-generated annotations will be used to improve the program which generates the annotations.

The authorship of all annotations will be recorded and, in general, the texts and annotations will be released in a manner which permits further linguistic, literary, or historical study.-->