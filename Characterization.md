# Characterization of textual data in idigbio

1. What fields are relevent?
1. How much data is in each one?
1. What is the distribution of length of text in these fields?
1. How many non-word characters are there - ie how likely is it that parsing is more appropriate than mining? How can we exclude these fields from mining techniques (alternatively compare/contrast including them) - Determining structured, semi-structured, weakly structured content
1. What facets yeild what sizes of document collections? What facets are we likely to be able to find information from - different ontologies apply at different levels of information. Can we make facets customization or automatically cluster withing a facet to reveal new facets? EG "Is there a difference in weights between geographical areas of a specific species?"
1. Zipf's law graph - term frequency in all comments overall, maybe split by fields?

## Concept proportions

What number of documents are labeled with concepts? Conditional proportions too for multiple concept relationships. What concepts are most likely to be found in notes? Compare and contrast contents of fields, different facets. -- Requires that we can label concepts of course. Concepts have hiearcy -> "taxonomoy", "determination", "genus", can we make statements about the proportion of different levels? What concepts appear together most frequently? What concepts are most strongly associated> (Not the same Q).

Cosine similarity clustering - can we find correlations between clusters and other fields like collection code or taxonomic group? Would give good ideas for faceting?

n-grams as basis for pulling out concepts - replace numbers with NUMBER token