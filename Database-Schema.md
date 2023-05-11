```
Book # the conceptual document
 - [assorted authorship metadata]
Manuscript # a specific (physical) copy of the document, for dealing with variation in a scribal tradition
 - link:Book
 - [assorted metadata]
Chapter
 - link:Book
 - int:Order
Sentence # by verses if there's a standard, otherwise syntactically into sentences
 - link:Chapter
 - link:Manuscript
 - int:Order
AnnotationType
 - str:Name
Annotation # there will be a text file of this data which can be queried separately (not going through the database)
 - link:Chapter
 - link:Manuscript
 - link:AnnotationProject
 - link:AnnotationType
AnnotationLayer
 - link:Book
 - link:AnnotationType
 - link*:AnnotationLayer # prereqs
AnnotationProject
 - link+:User
 - link+:AnnotationLayer
 - bool:Public
 - link?:AnnotationProject # forked from
 - [license+citation info]
```