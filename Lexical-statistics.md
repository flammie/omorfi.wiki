Lexemes in database:

```
$ wc -l src/lexical/lexemes/lexemes.tsv
411868 src/lexical/lexemes/lexemes.tsv
$ wc -l src/lexical/attributes/proper-classes.tsv
273635 src/lexical/attributes/proper-classes.tsv
```


Additional lexemes with case-by-case inflections (Kotus class 51):

```
$ sed -n 's/^\[WORD_ID=\([^]]*\).*/\1/p' src/morphology/hacks/51.lexc | sort | uniq | wc -l
812
$ sed -n 's/^\[WORD_ID=\([^]]*\).*\[POS=\([^]]*\).*/\1 \2/p' src/morphology/hacks/51.lexc | sort | uniq | cut -f2 -d' ' |
 sort | uniq -c
     99 NOUN
    705 NUMERAL
      8 VERB
```

Lexemes per morphological word-class:

```
$ cut -f2 src/lexical/lexemes/lexemes.tsv | sed 's/^\W*\([A-Z]\+\)_.*/\1/' | sort | uniq -c
  18767 A
   2560 ACRO
 372131 N
    195 NUM
   7256 PCLE
     78 PRON
     42 SYMBOL
  10881 V
```

Lexemes in different particle classes:

```
$ cut -f3 src/lexical/attributes/particle-classes.tsv | sed 's/.*=\([^|]*\).*/\1/' | sort | uniq -c
    483 Abbreviation
    475 Adposition
   5666 Adverb
     84 Conjunction
    341 Interjection
     14 Qualifier [=Adjective]
    465 Unspecified [=Particle]
```

Paradigms per morphological word-class:

```
$ cut -f2 src/lexical/lexemes/lexemes.tsv | tr -d '"[],'\' | tr ' ' '\n' | sort | uniq | sed 's/_.*//' | sort | uniq -c
    127 A
     45 ACRO
    564 N
     25 NUM
     23 PCLE
     51 PRON
    220 V
  [1055]
```

Stem variations per class:

```
$ wc -l src/lexical/continuations/*-stems.tsv
  1040 src/lexical/continuations/acronym-stems.tsv
   640 src/lexical/continuations/adjective-stems.tsv
   669 src/lexical/continuations/digit-stems.tsv
  1785 src/lexical/continuations/noun-stems.tsv
    87 src/lexical/continuations/numeral-stems.tsv
   418 src/lexical/continuations/pronoun-stems.tsv
  1110 src/lexical/continuations/verb-stems.tsv
  5749 total
```

Inflectional affix sets:

```
$ wc -l src/lexical/continuations/*-inflections.tsv
   79 src/lexical/continuations/acro-inflections.tsv
  256 src/lexical/continuations/adjective-inflections.tsv
   81 src/lexical/continuations/digit-inflections.tsv
  240 src/lexical/continuations/noun-inflections.tsv
  175 src/lexical/continuations/numeral-inflections.tsv
  125 src/lexical/continuations/particle-inflections.tsv
  332 src/lexical/continuations/pronoun-inflections.tsv
  453 src/lexical/continuations/verb-inflections.tsv
 1741 total
```