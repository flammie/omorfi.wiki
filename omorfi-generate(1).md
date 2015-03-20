
```
OMORFI-GENERATE(1)               User Commands              OMORFI-GENERATE(1)



NAME
       omorfi-generate - generate Finnish word-forms from omor style specs

SYNOPSIS
       omorfi-generate.sh [OPTION] [FILENAME...]

DESCRIPTION
       Generate  word-forms  from  line separated omorfi specs. The specifica‐
       tions should be equal to what omorfi-analyse or omorfi-interactive cre‐
       ate, but depending on automaton, wider set of lemmata may be supported.

       -h, --help
              Print this help dialog

       -V, --version
              Print version info

       -v, --verbose
              Print verbosely while processing

       If no FILENAMEs are given, input is read from standard input.

EXAMPLES
       Regenerate all analysed strings:
              omorfi-analyse.sh | cut -f 2 | omorfi-generate.sh

COPYRIGHT
       Copyright  ©  2012  Tommi  A  Pirinen  Licence GPLv3: GNU GPL version 3
       <http://gnu.org/licenses/gpl.html>
       This is free software: you are free  to  change  and  redistribute  it.
       There is NO WARRANTY, to the extent permitted by law.



OMORFI                            March 2012                OMORFI-GENERATE(1)
```