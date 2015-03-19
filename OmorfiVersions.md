# Introduction #

In order to cite omorfi in scientific context you need a reproducible version, but Google has discontinued the Download feature on Google code site! This page details the release process and gives information about citing omorfi in your research. This page may also be useful to you if you are a distribution packager seeking for stable point releases, though last I heard Linux distros are also steering towards using version control systems as packaging targets. Even in this case you may want to know about the stability criteria.

# Unstable / development versions #

Development is carried on google code's version control system git, you can always find the latest and greatest by cloning the git repo and building it from there. Follow the instructions in the **Source** tab section **Checkout** of this page (this may change as google code evolves). Read the ReadMe. Here's an example:

```
cat > ~/.netrc
machine code.google.com login USERNAME password PASSWORD
<CTRL-D>
git clone https://code.google.com/p/omorfi/
cd omorfi
less README
[follow instructions]
```

# Stable releases #

Releases are considered stable when they fill following criteria:

  * No regressions in naive coverage over main corpora: Wikipedia (91 %), Gutenberg (96 %), FinnTreeBank (97 %), Europarl (98 %), JRC Acquis (93 %)
  * No regressions in the recall of FinnTreeBank 3 tagging (> 90 %)
  * Passes make check
  * spell-checker installation works with voikko, enchant

If you have further requirements for stability, please submit an automated test case that can be run using the command `make check` or `make distcheck` during the release process. For examples, see `test/ftb-test.py`, `test/europarl-coverage.sh`, etc.

## Releases tagged in git ##

Since **Google discontinued the downloads feature**, new releases are provided in git branch 'stable'. In order to use that, clone the repository from sources (as instructed above in [#Unstable](#Unstable.md)) and say `git checkout stable`.

You may be able to download a package by navigating to tab **Source** section **Browse**, dropdown **Branch** or **Tag**, then link **Download** select either **zip** or **tar.gz**. This is subject to change as google code evolves, check the recent instructions from the google code's support.

## Releases before 2014 ##

**This is for seriously outdated versions, for reproducibility.**

The release 20130829 available in the hidden Downloads section from before **Google discontinued downloads** does no longer work out of the box with current HFST. I (Flammie) got it installed using following procedure:

```
make clean
for f in src/morphology/roots/*.lexc; do sed -i -e 's/^\([^:]*[^%]\) \(.*:\)/\1% \2/' $f; done
for f in src/morphology/roots/*.lexc; do sed -i -e 's/^\([^:]*[^%]\) \(.*:\)/\1% \2/' $f; done
for f in src/morphology/roots/*.lexc; do sed -i -e 's/^\([^:]*[^%]\) \(.*:\)/\1% \2/' $f; done
make
```

The reason for this is that previous versions `hfst-lexc` may have been more lenient towards unescaped white-space, all cases of ' ' in lexicons need to be replaced with '% '.

The installed scripts refer to wrong automata. The easiest way to fix this is to download patch from [r04c4e27b551a](https://code.google.com/p/omorfi/source/detail?r=04c4e27b551a2bdef8cdc91e97b2c4b3a79f7d3b) or going to git clone and creating patch using commands:

```
git clone https://code.google.com/p/omorfi/
cd omorfi
git format-patch -1 04c4e27b551a
cd ../omorfi-20130829/
mv ../omorfi/0001-Use-configured-format-to-refer-to-automaton.patch .
patch -p1 < 0001-Use-configured-format-to-refer-to-automaton.patch
./configure
make
(sudo) make install
```

Another possibility is to switch back to the outdated, omor style tagging. This was also broken at that time with missing distribution files. This can be worked around:

```
for f in src/morphology/hacks/*.lexc ; do cp -v $f ${f/-ftb3/} ; done
```

The resulting tagging will be off for hacks but it's usable.

For analysis and generation only, you may also download the automaton binary.

<a href='Hidden comment: 
vim: set ft=googlecodewiki:
'></a>