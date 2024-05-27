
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

# fft_outcomes

* outcomes_levels
  * train
  * test

|tree|level|n_decide|p_decide|n_hi|n_mi|n_cr|n_fa|n_correct|n_error|p_correct|p_error|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:-----|:-----|:-----|
|1|1|10|.10|8|2|NA|NA|8|2|.80|.2|


|Column|Definition|Type|
|:----|:-----|:----|
|tree|The tree index|integer|
|level|The level index within a tree|integer|
|n_decide|The number of cases decided at this level|Integer|
|p_decide|The proportion of all cases in the data decided at this level|numeric|
|n_hi|The number of hits at this level|integer|
|n_mi|The number of misses at this level|integer|
|n_cr|The number of correct rejections at this level|integer|
|n_fa|The number of false alarms at this level|integer|
|n_correct|The number of total correct decisions at this level|integer|
|n_error|The number of error decisions at this level|integer|
|p_correct|The proportion of decision at this level that are correct|integer|
|p_error|The proportion of decision at this level that are errors|integer|


* outcomes_trees
  * train
  * test
