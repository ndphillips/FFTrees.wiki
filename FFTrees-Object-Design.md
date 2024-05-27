
The goal of this page is to document a proposed set of object designs


# Objects

|Object|Creation Function|
|:------|:-----------|
|fftrees|`fft_create_fftrees()`|
|fft_definition|`fft_create_definition()`|
|fft_level_stats|`fft_create_level_stats()`|
|fft_decisions|`fft_create_decisions()`|
|fft_accuracy|`fft_create_accuracy()`|

# fftrees

```
-definitions
  - tree_definitions
-level_stats
  - train
  - test
-decisions
  - train
  - test
- accuracy
  - train
  - test
- params
  - formula
  - algorithm
  - goal
  - max.levels
  - ...
```
# fft_definition

Definitions of FFTs

* tree_definitions
  * A tbl with one-row-per tree / level combination in the tree.

|Column|Type|Definition|
|:-----|:----|:---------|
|tree|||

|tree|level|in_words|class|cue_name|direction|threshold|exit|
|:----|:----|:----|:----|:----|:----|:----|:-----|
|1|1|If thal = ['rd', 'fd'] then FALSE|factor|thal|=|['rd', 'fd']|FALSE|
|1|2|If age > 30, then TRUE|numeric|age|...|...|
|1|3|If education > 1 then TRUE, otherwise FALSE|numeric|...|...|...|
|2|1|...|...|...|...|...|
|2|2|...|...|...|...|...|






* in_words


# fft_level_stats

# fft_outcomes
