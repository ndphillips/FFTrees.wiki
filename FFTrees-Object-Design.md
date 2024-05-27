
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
- tree_stats
  - train
  - test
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

* definition_levels
  * A tbl with one-row-per tree / level combination in the tree.

|tree|level|in_words|class|cue_name|direction|threshold|exit|
|:----|:----|:----|:----|:----|:----|:----|:-----|
|1|1|If thal = [rd, fd] then decide Diseased|factor|thal|=|[rd, fd]|1|
|1|2|If cp != [a], then decide Healthy|factor|cp|!=|[a]|0|
|1|3|If ca <= 0 then decided Healthy, otherwise decide Diseased|numeric|ca|<|0|.5|
|2|1|...|...|...|...|...|
|2|2|...|...|...|...|...|

# tree_stats

A tbl with one-row-per-tree

|tree|n_levels|cues|
|:----|:-----|:----|
|1|3|3|
|2|4|4|
|3|3|3|






* in_words


# fft_outcomes
