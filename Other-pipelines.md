# Introduction #

The main products of omorfi: ambiguous morphological analysis or segmentation, are not very interesting by themselves. This page shows some pipelines connecting omorfi to other products

TOC

# Omorfi as Moses' factored model #

You can use omorfi as a [factored model](http://www.statmt.org/moses/?n=Moses.FactoredTutorial) in Statistical machine translation system [Moses](http://statmt.org/moses). The helper script located in src/python/omorfi-factorise.py can produce output with four factors pulled from 1-best list of omorfi installation. The factors are:

  * (surface)
  * lemma
  * Google universal pos
  * full morphological analysis
  * suffix morphs

Apart from suffix morph factor, the things are standard.

# Omorfi as apertium monodix #

The default installation prepares an apertium-style .dix file but you cannot compile it with apertium's current versions since it isn't suitable for complex morphologies. The compiled HFST binary can be used in apertium and is imported into their repository on every major release.

# Omorfi disambiguated with VISLCG-3 #