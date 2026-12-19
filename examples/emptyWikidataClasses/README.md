# Empty classes in Wikidata

Wikidata sorts things into classes, and a class can be a subclass of
another. Some statements ("disjoint union of", P2738) say that certain
classes have no member in common. A class that is a subclass of two
such classes cannot have any members: it is empty, which points to a
mistake in Wikidata. This example looks for empty classes among the
classes that these statements name.

The example shows:
- how to import Wikidata content with SPARQL,
- how to find all properties that are special cases of a property
  (its subproperties), with the wdt: IRIs that statements use,
- how to find the topmost empty classes, even if a class is a subclass
  of itself through other classes (a cycle).

Wikidata may have no such cycles now, but a program that looks for
modelling mistakes should be ready for them.
