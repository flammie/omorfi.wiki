**[Google has discontinued "Downloads" for google code in January 14th 2014](http://google-opensource.blogspot.fi/2013/05/a-change-to-google-code-download-service.html). For this reason you must use git or unofficial packages for omorfi from now on out.**

# Omorfi–Open morphology for Finnish #


An open source project to produce finite-state language models of Finnish language based on freely available open source lexical data. This repository contains scripts to manage the lexical data as well as scripts to generate some reference implementations.

The output formats for data are:

  * HFST lexc, twolc and regexes (FLOSS systems cloning _Finite State Morphology_ (2003) by Beesley and Karttunen)
  * voikko
  * apertium
  * kotus-sanalista
  * LMF (under construction)
  * Tab-separated values

The end-user applications we support are:

  * _morphological analysis_ (classification and segmentation) and generation
  * _stemming_
  * _spell-checking and correction_
  * _machine translation_

The database and applications can be accessed using simple interfaces via:

  * bash
  * python
  * java

## Downloads ##

**Please note that google has discontinued "Downloads" and there are currently no new releases apart from the source code in the "Source" tab above.** Please use tags named after dates and the branch _stable_ if you are planning on carrying longer research project or writing a publication, _master_ is not suitable for this due to fast development pace.

## Documentation ##

The most up-to-date technical documentation is in the Google code's wiki, accessible from this site's navigational thingamajigs, or you can go through the OmorfiFrontPage wiki page. The list of scientific OmorfiArticles is maintained in the wiki as well. LexicalStatistics provides some overview of the current data. The ReadMe copied from source distribution's README should be useful as a starting point.

As google has **discontinued downloads**, instructions about versions, stability and using omorfi in scientific context fulfilling reproducibility criteria can be found on wiki page OmorfiVersions.

## Forks and branches ##

If you're more comfortable with traditional, unweighted, Beesley-Karttunen style _Finite-State Morphology_, the generated lexc files from this lexical data are maintained at the svn repository of University of Tromsø/Giellatkeno available at http://giellatekno.uit.no and/or http://divvun.no, that branch is synchronised with their morphologies of other (mainly uralic) morphological analysers and tools. That project is also free/open source and has the advantage of having more resources and workers around it. Another regularly re-generated simple single-file no-frills lexc version is available at apertium project's version control.

Note that the other places where you may find omorfi are:  http://gna.org/projects/omorfi, the old omorfi project site that was moved here when gna.org had intermittent system failures, and https://kitwiki.csc.fi/twiki/bin/view/KitWiki/OMorFiHome, which was also moved here when I found out the maintainers of the service had dropped maintenance of the wiki site. If you do find omorfi from somewhere else, please let me know–it is always interesting to know that it gets used.

## Contacts ##

If you want to discuss about omorfi in Finnish or English, the IRC channels [#omorfi](irc://Freenode/#omorfi) and [#hfst on Freenode](irc://Freenode/#hfst) are available for immediate chats, the google group discussion list omorfi-devel@groups.google.com can also be used. Private email and its related gtalk account are also available, but for issues that may interest larger audiences IRC and mailing lists are better solution because archives provide good interface to FAQs.

## Alternatives ##

Omorfi is not the only Finnish morphology in the market. If you are looking for nicer alternatives, I strongly recommend the stable and well tested [suomi-malaga](http://voikko.sf.net) of voikko fame.

Grammatical Framework carries excellent resources for Finnish, and it's written all in _Haskell_!

If you are not against _commercial, closed-source_ products, I hear there are some of those in existence too.