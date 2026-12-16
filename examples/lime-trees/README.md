# Find old trees in Dresden

The city of Dresden publishes data on its trees: species, age and
height. This example finds the old trees of one kind, such as lime
(linden) trees, and looks up all species and varieties of that kind
in Wikidata. Parameters set the kind of tree and how old a tree must
be; change them to look for other trees.

The example shows:
- how to read a CSV file with a format for each column,
- how to fetch data from a SPARQL query service,
- how a rule can follow a chain of facts step by step, here from a
  genus down to all its species and varieties,
- how to use parameters to adapt a program,
- how to take apart a text with a language tag (STR and LANG).
