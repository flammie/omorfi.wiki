# Automata sizes

While automata sizes are dependent on the underlying enginery, some changes in dictionary structures and implementations can greatly affect the sizes and thus efficiency of the stuff. This page shows automated test results of that for omorfi releases.


# Automated size tests

These are in ascending order of tiem since I >> them to the end of the file.

## 2014-04-01 (manual tests)

### ../src/dictionary.default.hfst sizes

| *Feature* | *Value* |
|:----------|--------:|
| file size | 52M |
| states |  652713 |
| arcs |  2893005 |
| average arcs per state |  4.432277 |
| average input epsilons per state |  0.417595 |
| average input ambiguity |  1.095717 |
| average output ambiguity |  1.095717 |

### ../src/generation.ftb3.hfst sizes

| *Feature* | *Value* |
|:----------|--------:|
| file size | 69M |
| states |  652713 |
| arcs |  2893005 |
| average arcs per state |  4.432277 |
| average input epsilons per state |  0.326942 |
| average input ambiguity |  2.024982 |
| average output ambiguity |  1.095717 |

### ../src/lemmatize.default.hfst sizes

| *Feature* | *Value* |
|:----------|--------:|
| file size | 52M |
| states |  652713 |
| arcs |  2893005 |
| average arcs per state |  4.432277 |
| average input epsilons per state |  0.417595 |
| average input ambiguity |  1.095717 |
| average output ambiguity |  2.024982 |

### ../src/morphology.ftb3.hfst sizes

| *Feature* | *Value* |
|:----------|--------:|
| file size | 88M |
| states |  652713 |
| arcs |  2893005 |
| average arcs per state |  4.432277 |
| average input epsilons per state |  0.417595 |
| average input ambiguity |  1.095717 |
| average output ambiguity |  2.024982 |

